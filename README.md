# TWRP 12.1 (3.7.1_12) for Redmi 6A (cactus)

在 MT6762、内核 4.9.190、A-only、无 DRM 的 Redmi 6A 上构建 TWRP 3.7.1_12。

## 设备树

`device/` 是从官方 `TeamWin/android_device_xiaomi_cactus`（android-9.0）迁移来的，
关键改动：

| 项 | 9.0 | 12.1 |
| --- | --- | --- |
| 产品继承 | `vendor/omni/config/common.mk` | `vendor/twrp/config/common.mk` |
| 产品名 | `omni_cactus` | `twrp_cactus` |
| 头部版本变量 | `BOARD_BOOTIMG_HEADER_VERSION` | `BOARD_BOOT_HEADER_VERSION` |
| SAR | `BOARD_BUILD_SYSTEM_ROOT_IMAGE := true` | 已移除，改 false |
| Soong | 无 | 加了 `Android.bp` |
| API | 28 | 28（保持设备原始值） |

内核参数（`0x40078000` / pagesize 2048 / header v1 / `Image.gz-dtb` /
`bootopt=64S3,32N2,64N2`）全部沿用原值，这些是 bootloader 的硬性要求。

## 已知不确定项

1. **4.9 内核对 Android 12**：查过 bionic `libc_init_common.cpp`、`linker.cpp`
   都没有内核版本硬检查，缺失的 `clone3`/`openat2`/`faccessat2` 会回退旧 syscall，
   但 AOSP 12 的完整用户态没在 4.9 上验证过，可能仍有未知问题。
2. **12.1 的构建规则**比 9.0 严格，`twrp_cactus-eng` 的 lunch 目标、
   设备树必需项可能需要按首次构建报错再补。
3. **完全没在真机上跑过**。

## 产物

Actions 跑完后下载 `recovery-cactus-12.1`，里面有
`recovery-cactus-12.1.img` 和 `SHA256SUMS`。

刷之前务必备份现有 recovery 分区。
