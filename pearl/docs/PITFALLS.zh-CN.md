# pearl 移植踩过的 4 个坑

按遇到顺序。每条写清 **现象 / 判断 / 结论**。

---

## 1. KSU overlay 合并目录继承模块目录标签 → `library not found` + SF abort

**现象**

模块装上第一次重启：亮背光、无显示，等 4 分钟无重启；adb 在线，`sys.boot_completed` 为空，
`init.svc.surfaceflinger=restarting`、`init.svc.zygote=restarting`。

logcat 里刷屏：

```
F linker  : CANNOT LINK EXECUTABLE "/vendor/bin/hw/android.hardware.media.c2@1.2-mediatek-64b":
            library "libdpframework.so" not found: needed by /vendor/lib64/libcodec2_mtk_vdec.so in namespace (default)
F linker  : CANNOT LINK EXECUTABLE "/vendor/bin/mnld": library "libmnl.so" not found: needed by main executable
F linker  : CANNOT LINK EXECUTABLE "/vendor/bin/hw/camerahalserver": library "libmtkcam_stdutils.so" not found
```

crash buffer 里 SurfaceFlinger：

```
Abort message: 'couldn't find an OpenGL ES implementation, make sure one of persist.graphics.egl,
                ro.hardware.egl and ro.board.platform is set'
  #03 libEGL.so (android::Loader::open(android::egl_connection_t*)+1400)
  #06 libsurfaceflinger.so (SkiaGLRenderEngine::create(...)+44)
```

**判断**

文件明明都在（`/vendor/lib64/libdpframework.so -> mt6895/libdpframework.so`），但看目录标签：

```
$ ls -ldZ /vendor/lib64/egl /vendor/lib64/egl/mt6895 /vendor/lib64/mt6895 /vendor/etc/permissions
drwxr-xr-x 1 root root  u:object_r:shell_data_file:s0   /vendor/lib64/egl
drwxr-xr-x 1 root root  u:object_r:shell_data_file:s0   /vendor/lib64/egl/mt6895
drwxr-xr-x 1 root root  u:object_r:shell_data_file:s0   /vendor/lib64/mt6895
drwxr-xr-x 1 root root  u:object_r:shell_data_file:s0   /vendor/etc/permissions
```

文件本身的标签是对的（`same_process_hal_file` / `vendor_configs_file`），错的是**目录**。
KSU 的 overlay 合并目录 inode 继承上层（模块目录）的标签；模块目录在 `/data/adb/modules` 下默认
`shell_data_file`，vendor 进程无法 search 这些目录。bionic 的 linker 对任何 `open()` 失败（含 `EACCES`）
都统一报 `library "xxx" not found`，所以看起来像文件不存在。

K60E（Magisk）没踩到是因为 Magisk 的 magic mount 是逐文件 bind，不会合并目录；KSU 元模块
（hybrid_mount / magic_mount_rs）用 overlayfs，才会继承目录标签。

**结论**

`post-fs-data.sh` 与 `install_module.sh` 里把目录也 chcon：

```
chcon u:object_r:same_process_hal_file:s0  .../lib64/egl .../lib64/egl/mt6895 .../lib64/mt6895
chcon u:object_r:vendor_configs_file:s0    .../etc .../etc/permissions
chcon u:object_r:vendor_file:s0            .../firmware .../lib64
```

注意：在已启动的系统里对模块目录 `chcon` **不会**刷新 overlay 已缓存的 inode 标签
（`ls -ldZ /vendor/...` 还是旧的 `shell_data_file`），必须重启，让 KSU 挂载时直接拿到正确标签。
重启后合并目录标签正确，SF 正常起、`GLES: v1.r54p1-11eac0`。

---

## 2. 5.10.209 的 r54 ko 能直接加载到 pearl 5.10.236（`CONFIG_MODVERSIONS=y`）

**现象**

`k60e/blobs/vendor_dlkm/mali_kbase_mt6895.ko` 的 vermagic 是
`5.10.209-android12-9-o-gcb6a7153770c SMP preempt mod_unload modversions aarch64`，
pearl 内核是 `5.10.236-android12-9-00003-gfb24cf99ad97-ab14313284`，`CONFIG_MODVERSIONS=y`、
`CONFIG_MODULE_FORCE_LOAD` 没开；直接 `insmod` 却加载成功，kbase 报 `r54p1-11eac0 (UK version 1.38)`。

**判断**

5.10 `kernel/module.c` 的 `same_magic(amagic, bmagic, has_crcs)` 在模块带 `__versions` 时跳过第一段
（到空格为止的版本号），只比较 ` SMP preempt mod_unload modversions aarch64`。

CRC 用 pearl 原厂 `/vendor_dlkm/lib/modules` 下 227 个 ko 的 `__versions` 建库（2838 个符号）比对：

```
r54 kbase: 353 条 → 341 条与 pearl 原厂完全一致，0 条不一致，12 条库里没有
  12 条：memchr __module_get __kfifo_out_peek param_ops_ullong of_dma_is_coherent work_busy
         cancel_work memdup_user __lock_page strim thermal_cooling_device_register stack_trace_save_tsk
        （都是原厂模块没引用到的通用内核符号，实测加载通过）
r54 mgm / prot_alloc: 全部命中
380 个未定义符号在 pearl kallsyms 里都能找到
```

**结论**

不需要重编 ko，也不需要改 vermagic。以后若换别的内核版本，先按这个方法比一遍 CRC；
只有原厂模块没引用到的符号会漏网，真遇到 `disagrees about version of symbol` 再从模块的
`__versions` 里删掉对应条目（内核只对存在的条目做校验，缺条目只打印 `no symbol version for ...`）。

---

## 3. KSU 下 `magiskpolicy` 不存在，但属性和 sepolicy 照样生效

**现象**

`post-fs-data.sh` 里 `MP=/data/adb/magisk/magiskpolicy` 在 KSU 下不存在，那段 `--live` 不会执行；
但 `getprop | grep -c ro.vendor.arm` = 56，logcat 里也没有
`Access denied finding property "ro.vendor.arm.*"`。

**判断**

KernelSU 的 `ksud` 在 post-fs-data 阶段自动加载每个模块的 `system.prop`（resetprop）和
`sepolicy.rule`（`ksud sepolicy apply`）。单独验证：

```bash
adb shell "su -c '/data/adb/ksud sepolicy apply /data/adb/modules/r54gpu/sepolicy.rule'"
# 返回 0
```

`post-fs-data.sh` 里逐条 resetprop 一次 `system.prop` 只是幂等兜底（日志 `system.prop applied: 56`）。
`ro.*` 属性原本不存在，resetprop 在 post-fs-data 写入后后续进程都能读到。

**结论**

不需要改 `sepolicy.rule`；KSU 下 `magiskpolicy` 缺失可以忽略。pearl 上 shell 用户也能读到这些属性
（`getprop | grep -c arm.egl.configs` = 44），logcat 里没有 `ro.vendor.arm.*` 的拒绝记录。

---

## 4. 原厂 GPU 频率已经到 950 MHz

**现象**

`/proc/gpufreqv2/gpu_working_opp_table` 有 6 档，`[00] freq: 950000`；
`gpufreq_status` 里 `FmeterFreq: 950015`。

**结论**

pearl 不需要 xaga 的 gpueb 固件 5 字节补丁，也不要动 gpueb（RSA 签名）。r54 直接跑原厂
`gpufreq` / `gpueb` / `ged`（只换 kbase / mgm / prot_alloc 三个）。
