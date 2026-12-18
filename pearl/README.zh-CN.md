# Mali r54p1 on Redmi Note 12T Pro (pearl / MT6895)

把 MT6895/MT6896 的 Mali r54p1 GPU 栈搬到 **Redmi Note 12T Pro（pearl，MT6895，平台报 mt6895）**。
和仓库根的 xaga 移植、`k60e/` 的 K60E 移植、`qqcandy/` 的 OPPO 移植是同一套 DDK
（r54p1-11eac0，UK 1.38），落盘方式沿用 `k60e/` 的 systemless 热替换，只是 root 换成了 KernelSU。

## 结果

```
GLES: ARM, Mali-G610 MC6, OpenGL ES 3.2 v1.r54p1-11eac0.3421…dae7314f…
sys.boot_completed=1   surfaceflinger=running
dumpsys gfxinfo com.android.systemui → Pipeline=Skia (Vulkan)
dmesg → mali 13000000.mali: CSF firmware was successfully initialized by process 'surfaceflinger'
```

| 项 | 值 |
|---|---|
| `android.hardware.vulkan.version`（PackageManager 特性） | 4206592（1.3.0） |
| `android.software.vulkan.deqp.level` | 132711169（2025-03-01） |
| `ro.vendor.arm.egl.configs.*` / `ro.vendor.arm.gralloc.*` | 44 / 12 条（原厂一条都没有，由模块 `system.prop` 注入） |
| HWUI | `debug.hwui.renderer=skiavk` + `ro.hwui.use_vulkan=true` → Skia (Vulkan) |
| SurfaceFlinger 合成 | `debug.renderengine.backend=skiagl`（保持 GL） |
| GPU 最高频 | 原厂 OPP 已是 950 MHz（`Index 0 = 950000`，`FmeterFreq 950015`），不需要改 gpueb 固件 |

Vulkan 1.4 的 `VULKAN14=1` 可选补丁沿用 k60e，默认不开（驱动原本自报 1.3.305）。

## 目标机

| 项 | 值 |
|---|---|
| 机型 | Redmi Note 12T Pro / `pearl`（23054RA19C） |
| 指纹 | `Redmi/pearl/pearl:15/AP3A.240905.015.A2/OS3.0.3.0.VLHCNXM:user/release-keys` |
| 平台 | MT6895（`ro.boot.hardware=mt6895`，模块名/路径都是 mt6895） |
| 内核 | `5.10.236-android12-9-00003-gfb24cf99ad97-ab14313284`（官方内核，`CONFIG_MODVERSIONS=y`） |
| vendor | Android 12 时代（VNDK 31） |
| system | Android 15（HyperOS OS3.0.3.0.VLHCNXM） |
| 原厂 DDK | r32p1-01eac0（UK 1.18）→ 目标 r54p1-11eac0（UK 1.38） |
| root | KernelSU 3.3.2 LKM（uapi 7）+ 元模块 hybrid_mount 6.2.6 |

## 和 k60e 的不同

1. **用 KernelSU，不用 Magisk**：用户态文件靠元模块 `hybrid_mount`（overlay）挂到 `/vendor`；
   `system.prop` 与 `sepolicy.rule` 由 `ksud` 在 post-fs-data 自动加载（`resetprop` / `sepolicy apply`）。
   `post-fs-data.sh` 里 `magiskpolicy --live` 那段在 KSU 下找不到可执行文件，会自动跳过，无副作用。
2. **内核模块直接复用 k60e 的 r54 三个 ko**：它们是 5.10.209 内核编的（带 `__versions`），
   pearl 官方内核 5.10.236 开了 `CONFIG_MODVERSIONS`，能加载是因为 5.10 的 `same_magic()` 对带 CRC 的模块
   忽略版本号前缀、只比较 ` SMP preempt mod_unload modversions aarch64`；CRC 353 条里 341 条与 pearl
   原厂 227 个模块的 CRC 库一致，剩下 12 条原厂模块没引用过的通用符号（`memchr` 等）未验证，实测加载通过。
   同样在 `post-fs-data.sh` 里 `rmmod` 原厂三个 → `insmod` r54 三个即可（SF 启动前模块 refcnt 为 0）。
3. **原厂没有任何 `ro.vendor.arm.*` 属性**（`getprop | grep -c ro.vendor.arm` = 0），
   44 条 EGL config + 12 条 gralloc 全靠模块 `system.prop` 注入；`sepolicy.rule` 放行 app/SF 读 `vendor_default_prop`。
4. **KSU overlay 的目录标签**（新坑）：模块目录在 `/data/adb/modules/r54gpu` 下默认是 `shell_data_file`，
   overlay 合并出来的 `/vendor/lib64/egl`、`/vendor/lib64/egl/mt6895`、`/vendor/lib64/mt6895`、
   `/vendor/etc/permissions` 会继承这个标签，vendor 进程无法遍历 → 大量 `library "libdpframework.so" not found`、
   SF 报 `couldn't find an OpenGL ES implementation` 后 abort。`post-fs-data.sh` / `install_module.sh`
   里把目录也 chcon（详见 `docs/PITFALLS.zh-CN.md` 第 1 条）。
5. **GPU 调频**：pearl 原厂 gpufreq OPP 表已经带 950 MHz，不需要 xaga 的 gpueb 固件补丁。

## 目录

```
pearl/
├── README.zh-CN.md
├── docs/
│   ├── PITFALLS.zh-CN.md      4 个坑：现象 / 判断 / 结论
│   └── PORTING.zh-CN.md       从零复现的操作步骤
├── files/
│   ├── module.prop            模块描述
│   ├── system.prop            44 条 EGL + 12 条 gralloc
│   ├── post-fs-data.sh        目录/文件 chcon + 内核模块热替换 + 属性
│   ├── sepolicy.rule          放行 app/SF 读 ro.vendor.arm.*（KSU 自动加载）
│   ├── mali_platform.config   AGT 频率 + OSU 受保护堆名
│   └── *.xml                  Vulkan version / deqp level 声明
└── scripts/
    ├── build_module.sh        组装模块 r54_pearl.zip
    └── install_module.sh      设备端安装（chmod + chcon，含目录）
```

> r54 的 10 个用户态库、3 个内核模块、5 个补充库、UK 1.38 固件与 `k60e/` 完全共用，不重复放进本目录：
> `build_module.sh` 直接读仓库根 `blobs/vendor/` 与 `k60e/blobs`、`k60e/firmware`。
> 构建依赖：`python3` + `capstone`（`pip install capstone`，仅打可选补丁时用）。

## 安装

```bash
# 1) 组装模块（在电脑上；需要 python3 + capstone）
pip install capstone
bash scripts/build_module.sh            # 产出 r54_pearl.zip

# 2) 推到手机并安装（KernelSU root）
adb push r54_pearl.zip /data/local/tmp/
adb push scripts/install_module.sh /data/local/tmp/
adb shell "su -c 'sh /data/local/tmp/install_module.sh /data/local/tmp/r54_pearl.zip'"

# 3) 重启
adb reboot
```

## 验证

```bash
adb shell 'dumpsys SurfaceFlinger | grep -m1 "^GLES:"'        # v1.r54p1-11eac0
adb shell 'getprop | grep -c arm.egl.configs'                 # 44
adb shell 'getprop | grep -c arm.gralloc'                     # 12
adb shell 'cat /sys/module/mali_kbase_mt6895/version'         # r54p1-11eac0 (UK version 1.38)
adb shell 'od -An -tx1 /sys/module/mali_kbase_mt6895/notes/.note.gnu.build-id'   # …ef95cf04…
adb shell 'dumpsys gfxinfo com.android.systemui | grep -m1 Pipeline'             # Skia (Vulkan)
adb shell 'dmesg | grep -i "CSF firmware"'                    # successfully initialized
```

## 回滚

```bash
adb shell "su -c 'rm -rf /data/adb/modules/r54gpu'"
adb reboot
```

不刷任何分区，重启即回原厂 r32。出问题时只要 adb 还在，同样可以进 `adb shell` 删模块目录。

## 许可

`libGLES_mali.so` / `mali_kbase*.ko` / `mali_csffw.bin` / `libgpud.so` 等是 ARM / MTK 的专有二进制，
仅作移植对照与完整性记录，不适用本仓库的 GPL-2.0。分发前请自行确认授权条款。
