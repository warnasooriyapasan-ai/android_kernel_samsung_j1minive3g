# Linux 3.10.65 Kernel — Samsung Galaxy J1 Mini Prime (`SM-J106H` / `j1minive3g`)

[![Main Device Tree](https://img.shields.io/badge/Device_Tree-android__device__samsung__j1minive3g-2ea44f?style=flat-square)](https://github.com/warnasooriyapasan-ai/android_device_samsung_j1minive3g)
[![Release](https://img.shields.io/badge/Version-v0.2.0--beta.1-blue?style=flat-square)](https://github.com/warnasooriyapasan-ai/android_device_samsung_j1minive3g/releases/tag/v0.2.0-beta.1)

Linux `3.10.65` kernel source (branch `APIE_MEA`) for the **Samsung Galaxy J1 Mini Prime (`SM-J106H`, Spreadtrum `SC7727SE` / `sc8830`)**, tailored for **LineageOS 14.1 (`cm-14.1`, Android 7.1.2)**.

## Configuration
- **Defconfig:** `arch/arm/configs/j1minive3g-dt_defconfig`
- **Toolchain:** `arm-eabi-4.8`
- **Device Tree:** Spreadtrum separated `dt.img` (`dtbToolLineage` on `arch/arm/boot/dts/`)

## Key LineageOS 14.1 Fixes & Improvements
- **Wi-Fi Module (`sprdwl.ko`):** Enabled `CONFIG_SC2331=m` in `j1minive3g-dt_defconfig` so `sprdwl.ko` builds with matching vermagic for Spreadtrum Marlin `SC2331` Wi-Fi/BT.
- **Native AOSP USB MTP (`/dev/mtp_usb`):** Disabled `CONFIG_USB_ANDROID_SAMSUNG_MTP` (`9934b29`) so standard AOSP `f_mtp.c` creates `/dev/mtp_usb` for PC file transfer.
- **Reduced Kernel `dmesg` Spam & CPU Overhead:**
  - `75d100ec` — `drivers/net/wireless/sc2331/wlan_core.c`: defaulted `g_dbg = 0x0` (silencing verbose `[SC2331]` debug `printk` spam while keeping debugfs toggle intact).
  - `9ab43d60` — `drivers/misc/sdiodev/sdio_dev.c`: demoted routine Marlin wakeup/sleep/timer trace prints from `pr_err` to `pr_debug`.
- **SELinux & Graphics:** Built-in Mali-400 MP (`CONFIG_MALI400=y`) and SELinux policy v30 support.

## Companion Repositories & Bug Reports
- **Main Device Tree & Releases:** [`warnasooriyapasan-ai/android_device_samsung_j1minive3g`](https://github.com/warnasooriyapasan-ai/android_device_samsung_j1minive3g)
- **Vendor Blobs (`cm-14.1`):** [`warnasooriyapasan-ai/proprietary_vendor_samsung_j1minive3g`](https://github.com/warnasooriyapasan-ai/proprietary_vendor_samsung_j1minive3g)
- **Found a bug or need a fix?** Please open an issue in the main device repository: [Report an Issue](https://github.com/warnasooriyapasan-ai/android_device_samsung_j1minive3g/issues/new/choose).

## Credits
- **Antigravity (Google DeepMind)** — Autonomous AI Engineer (performed kernel defconfig tuning, MTP/Wi-Fi/logging fixes, and CI integration).
- **[@warnasooriyapasan-ai](https://github.com/warnasooriyapasan-ai)** — Project Guide & Hardware Tester.
- **Samsung Open Source** — Original `SM-J106H` Linux `3.10.65` kernel release (`APIE_MEA`).
