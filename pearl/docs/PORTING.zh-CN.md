# pearl 移植操作步骤

假设：已解锁 bootloader、KernelSU（3.x LKM）+ 元模块 `hybrid_mount` 已装、adb root 可用。

## 0. 确认环境

```bash
adb shell 'uname -r'
# 5.10.236-android12-9-00003-gfb24cf99ad97-ab14313284

adb shell "su -c 'zcat /proc/config.gz | grep -E \"MODVERSIONS|MODULE_FORCE_LOAD\"'"
# CONFIG_MODVERSIONS=y / # CONFIG_MODULE_FORCE_LOAD is not set

adb shell 'dumpsys SurfaceFlinger | grep -m1 "^GLES:"'
# 原厂：… v1.r32p1-01eac0 …

adb shell "su -c '/data/adb/ksud -V'"          # ksud 3.3.2 (uapi: 7)
adb shell 'ls /data/adb/modules/hybrid_mount'   # 元模块在
```

## 1. 组装模块

```bash
pip install capstone                   # 打可选补丁用
bash scripts/build_module.sh           # 产出 r54_pearl.zip
```

脚本从**仓库根** `blobs/vendor/` 取 10 个 r54 用户态库，从 `k60e/blobs/`、`k60e/firmware/` 取
3 个 r54 内核模块、5 个补充库和 UK 1.38 固件（与 k60e 共用，不重复放）。

模块内容：

```
r54gpu/
├── module.prop
├── system.prop                       44 EGL + 12 gralloc + ro.hwui.use_vulkan
├── post-fs-data.sh                   目录/文件 chcon + 内核模块热替换 + 属性
├── sepolicy.rule                     KSU 自动加载
├── ko/                               kbase / mgm / prot_alloc（r54）
└── system/vendor/
    ├── lib64/                        r54 库 + libc++ + 3 个 NDK 库 + 改过 atrace 的 libged
    ├── lib64/egl/                    MEOW 装载器 + 插件
    ├── lib64/egl/mt6895/             libGLES_mali.so
    ├── lib64/mt6895/                 arm.mali.platform / graphics-V5 / 三个 sysprop 库
    ├── firmware/                     mali_csffw.bin + mali_csffw_reload.bin
    └── etc/                          mali_platform.config + Vulkan 两个 xml
```

## 2. 安装

```bash
adb push r54_pearl.zip /data/local/tmp/
adb push scripts/install_module.sh /data/local/tmp/
adb shell "su -c 'sh /data/local/tmp/install_module.sh /data/local/tmp/r54_pearl.zip'"
adb reboot
```

安装脚本做四件事：解压到 `/data/adb/modules/r54gpu`、`chmod`、**逐条 chcon 文件**、**逐条 chcon 目录**
（见 PITFALLS 第 1 条，目录标签不对会表现成「library not found」）。

## 3. 验证

```bash
adb shell 'dumpsys SurfaceFlinger | grep -m1 "^GLES:"'
# GLES: ARM, Mali-G610 MC6, OpenGL ES 3.2 v1.r54p1-11eac0…

adb shell 'cat /sys/module/mali_kbase_mt6895/version'
# r54p1-11eac0 (UK version 1.38)

adb shell 'od -An -tx1 /sys/module/mali_kbase_mt6895/notes/.note.gnu.build-id' | tr -d ' \n'
# …ef95cf04a47c79cabb8bac8c51de534d7e2224e8

adb shell 'getprop | grep -c arm.egl.configs'            # 44
adb shell 'getprop | grep -c arm.gralloc'                # 12
adb shell 'dmesg | grep -i "CSF firmware"'               # successfully initialized
adb shell 'dumpsys gfxinfo com.android.systemui | grep -m1 Pipeline'
# Pipeline=Skia (Vulkan)

adb shell 'ls -ldZ /vendor/lib64/egl /vendor/lib64/egl/mt6895 /vendor/lib64/mt6895'
# 目录标签应为 same_process_hal_file，不能是 shell_data_file
```

## 4. 回滚

```bash
adb shell "su -c 'rm -rf /data/adb/modules/r54gpu'"
adb reboot
```

## 5. 不要做的事

- 不要只 chcon 文件不 chcon 目录；也不要 live chcon 完就以为生效（overlay 的 inode 标签已缓存，要重启）。
- 不要刷 `vendor` / `vendor_dlkm`：本移植全程 systemless，内核模块在 post-fs-data 热替换。
- 不要替换 `ged.ko` / `gpueb.ko`（r54 的 ged 依赖更新的内核符号，原厂 ged 导出符号够用）。
- 不要把 `magiskpolicy` 当必需：KSU 下由 `ksud` 自动加载 `sepolicy.rule`。
