# Samsung Galaxy J7 (SM-J700F / `j7elte`) — Stock TouchWiz 6.0.1 to LineageOS 18.1 (Android 11)

Complete documentation, telemetry, and standalone replication guide for upgrading a **Samsung Galaxy J7 (2015, `SM-J700F` / `j7elte`)** from **Stock Samsung TouchWiz (Android 6.0.1 Marshmallow)** to **LineageOS 18.1 (Android 11)** with **Magisk root** and verified post-install performance.

> **Want to replicate this yourself?** Follow the standalone, step-by-step instructions in [GUIDE.md](GUIDE.md) (written to be followed completely without LLM assistance).

---

## Project Timeline: What Was Actually Done (Stock → LineageOS 18.1)

1. **Device Audit & ROM Evaluation**
   - Connected the `SM-J700F` via ADB and verified it was running **Stock Android 6.0.1** (`J700FXXU4BVH1`) with **OEM Unlock enabled** (`sys.oem_unlock_allowed = 1`) and Knox warranty bit `0`.
   - Evaluated **GrapheneOS** (unsupported on Samsung), **Official Archived LineageOS 17.1** (Android 10, discontinued Feb 2022), **LineageOS 20.0 Alpha** by `html6405` (Android 13, in-call audio/RAM caveats), and chose **`Batuhantrkgl`'s Unofficial Stable LineageOS 18.1 (Android 11)** (`lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip`) as the best daily-driver balance for 1.5 GB RAM.
   - Removed all Google accounts before wiping to prevent Factory Reset Protection (FRP).

2. **Recovery Flashing & Overwrite Pitfalls (`samloader` → Battery-Pull Trick)**
   - Downloaded `Batuhantrkgl`'s matching `recovery.img` (LineageOS Recovery) and flashed it to `RECOVERY` using `samloader` (`v2.2.0`).
   - **Pitfall encountered:** Booting into Stock TouchWiz after flashing recovery triggered `/system/recovery-from-boot.p`, overwriting custom recovery back to stock. Solved by unplugging USB immediately after flash, pulling/reinserting the removable battery, and holding `Vol Up + Home` + `Power` (releasing `Power` at the Samsung logo) until **`RECOVERY BOOTING....`** appeared.

3. **LineageOS 18.1 (Android 11) Flash**
   - In LineageOS Recovery, formatted `/data` (`Factory reset -> Format data / factory reset`). Observed the harmless, known `j7elte` SELinux warning: `failed to clear BCB message: failed to open /dev/block/platform/13540000.dwmmc0/by-name/OTA: Permission denied`.
   - Sideloaded `lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip` via `adb sideload` (`Install completed with status 0`).

4. **GApps Signature Block → Switching to TWRP + Odin3 + Magisk**
   - Attempted to sideload `MindTheGapps-11.0.0-arm-20230922_081034.zip` (32-bit `arm`) in LineageOS Recovery, which rejected it with `Signature verification failed, install completed with status 2` because the recovery was built as `user/release-keys`.
   - Booted cleanly into **LineageOS 18.1** (`RQ3A.211001.001`), enabled **Developer Options → USB debugging** (plus Android 11 **Wireless debugging**), and rebooted to Download Mode via `adb reboot download`.
   - Packaged `twrp-3.7.0_9-0-j7elte.img` into `twrp-3.7.0_9-0-j7elte.tar` and flashed it in **Odin3 v3.13.3** (`AP` slot, **Auto Reboot unchecked**).
   - Booted into TWRP (`Vol Up + Home + Power`) and sideloaded **`Magisk-v30.7.zip`** (`Total xfer: 1.86x`), achieving verified root (`30.7:MAGISKSU` / `uid=0(root)`).

5. **microG / LSPosed Kernel Findings (`Linux 3.10.108`)**
   - Verified via `pm list permissions` that this LineageOS 18.1 build does not include `FAKE_PACKAGE_SIGNATURE` out of the box.
   - Tested **Zygisk + Vector v2.2**, **Zygisk + LSPosed v1.10.2**, and **Riru v26.1.7 + LSPosed v1.9.2-riru + microG Installer Revived**. All three injection frameworks deadlocked `system_server` or bootlooped on `j7elte`'s older **Linux 3.10** (`zygote32`) kernel.
   - Recovered cleanly via Magisk Safe Mode and `adb shell magisk --remove-modules`, leaving **Magisk v30.7 root (`su`)** active and stable without Zygisk/Riru modules.

6. **Post-Install App Compatibility (`LocalSend` & `Termux`)**
   - **`LocalSend`:** `v1.19.0` and `v1.18.2` (`arm32v7`) crash on launch (`SIGSEGV` in `libflutter.so`) because Flutter's **Impeller (OpenGLES)** renderer is incompatible with the J7's Mali-T720 GPU driver. Installed **`LocalSend v1.17.0`** (`LocalSend-1.17.0-android-arm32v7.apk`, Skia-based), which runs cleanly.
   - **`Termux`:** Verified modern `Termux (googleplay.2026.06.21)` with `bash 5.3.9` and `fastfetch` running on Android 11.

---

## System Telemetry, RAM & Storage Usage

Captured directly on the upgraded `SM-J700F` using `fastfetch` in **Termux** after **11 hours and 14 minutes** of continuous uptime:

![Termux fastfetch output on Samsung SM-J700F running LineageOS 18.1](Screenshots/Screenshot_20261201-083941_Trebuchet.png)

### Hardware & OS Summary

| Metric | Observed Value |
| :--- | :--- |
| **Device / Host** | `samsung SM-J700F` (`j7elte`) |
| **OS** | `Android REL 11 armv8l` (32-bit userspace on ARMv8, LineageOS 18.1) |
| **Build ID** | `RQ3A.211001.001 release-keys` |
| **Kernel** | `Linux 3.10.108-g2a746c1b` |
| **CPU** | `Cortex-A53*4 (4)` |
| **GPU** | `ARM Mali-T720 (2) @ 0.01 GHz [Integrated]` (idle clock) |
| **DE / WM** | `RQ3A.211001.001 release-keys` / `WindowManager (SurfaceFlinger)` |
| **Shell / Terminal** | `bash 5.3.9` / `Termux googleplay.2026.06.21` (`61` dpkg packages) |
| **Locale / Network** | `en_US.UTF-8` / `wlan0` (`192.168.1.76/24`) |
| **Uptime** | `11 hours, 14 mins` |

### RAM & zRAM Swap Calculation

| Memory Pool | Used | Total | Free | Utilization |
| :--- | :---: | :---: | :---: | :---: |
| **Physical RAM** | `898.07 MiB` | `1.33 GiB` (`1,361.92 MiB`) | **`463.85 MiB`** | **66% used** (`34.1%` free) |
| **Swap (zRAM)** | `349.35 MiB` | `1,020.75 MiB` | **`671.40 MiB`** | **34% used** (`65.8%` free) |

> **Calculation notes:** `1.33 GiB × 1,024 = 1,361.92 MiB` OS-accessible RAM (out of 1.5 GB physical LPDDR3, with ~174 MiB reserved by modem/GPU/hardware). Subtracting `898.07 MiB` leaves **`463.85 MiB`** of free physical RAM after 11+ hours of uptime.

### Storage Usage Calculation

| Partition / Mount | Filesystem | Used | Total | Free | Utilization |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **System (`/`)** | `ext4` (Read-only) | `1.16 GiB` | `2.02 GiB` | **`0.86 GiB`** | **57% used** (`43%` free) |
| **User Data (`/storage/emulated`)** | `fuse` | `2.23 GiB` | `11.89 GiB` | **`9.66 GiB`** | **19% used** (`81%` free) |
| **Combined Visible Partitions** | — | **`3.39 GiB`** | **`13.91 GiB`** | **`10.52 GiB`** | **24.4% used** |

---

## Performance Boost vs. Stock TouchWiz

1. **Eliminated TouchWiz Bloat & Reclaimed Storage:** LineageOS 18.1 uses only **`1.16 GiB`** on `/` and **`2.23 GiB`** on `/storage/emulated` (even with Termux + 61 `dpkg` packages installed), leaving **`9.66 GiB` (81%)** free on the 16 GB eMMC chip.
2. **Sustained Free RAM & zRAM Headroom:** Stock TouchWiz background services routinely starve 1.5 GB devices of memory. On LineageOS 18.1, **`463.85 MiB` (34.1%)** physical RAM remains free after 11+ hours of uptime, backed by **`1,020.75 MiB` of zRAM swap** (`671.40 MiB` free).
3. **Modern Android 11 API & TLS Compatibility:** Restores support for modern 32-bit ARM (`armv8l`) apps, current TLS certificate chains, Wireless Debugging, and modern Termux (`2026.06.21`) / `bash 5.3.9`.
4. **Clean Idle Behavior:** Without Samsung/Knox background services, the Mali-T720 GPU rests at `0.01 GHz` when idle.

---

## Repository Structure

Large binaries (`.zip`, `.img`, `.tar`, `.apk`, `.exe`) are excluded via `.gitignore` to respect GitHub's 100 MB file size limit. Checksums and download URLs are provided so every file can be independently fetched and verified.

```text
J7_LineageOS/
├── README.md                  # Project log, telemetry calculations, and performance summary
├── GUIDE.md                   # Standalone step-by-step replication guide (no LLM needed)
├── LICENSE                    # MIT License (for documentation)
├── .gitignore                 # Excludes large binaries/executables from Git tracking
├── link.txt                   # Direct upstream release URLs for ROM & MindTheGapps
├── checksums/
│   ├── lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip.sha256sum
│   └── twrp-3.7.0_9-0-j7elte.img.sha256
├── Screenshots/
│   └── Screenshot_20261201-083941_Trebuchet.png
│
│   # Local working directories (ignored by Git):
├── recovery/                  # TWRP (.img / .tar) and Lineage recovery (.img / .tar)
├── rom/                       # LineageOS 18.1 zip & MindTheGapps 11.0.0 zip
├── microg/                    # Magisk, Riru/LSPosed, FakeGApps, microG APKs/installer
└── tools/                     # Odin3 v3.13.3 & samloader v2.2.0
```

---

## Upstream Sources & Checksums

| Component | Source / Filename | SHA-256 Checksum |
| :--- | :--- | :--- |
| **LineageOS 18.1 (`j7elte`)** | [`lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip`](https://github.com/batuhantrkgl/Releases/releases/download/LineageOS-18.1-30072025-j7elte/lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip) | `3dca05c6b028dd5fe0fe338e502eba2178505fd3f259c718d3ad9b2d469bf9c1` |
| **MindTheGapps 11.0.0 (`arm`)** | [`MindTheGapps-11.0.0-arm-20230922_081034.zip`](https://github.com/MindTheGapps/11.0.0-arm/releases/download/MindTheGapps-11.0.0-arm-20230922_081034/MindTheGapps-11.0.0-arm-20230922_081034.zip) | Verify via GitHub release |
| **TWRP (`j7elte`)** | [`twrp-3.7.0_9-0-j7elte.img`](https://twrp.me/samsung/samsunggalaxyj7exynos.html) | `2514b5d5f39462faf84a0dce5b4d692038d7fd832f7af69679f7b3f20e63d2b8` |
| **Magisk** | `Magisk-v30.7.zip` / `Magisk-v30.7.apk` | Verify via GitHub (`topjohnwu/Magisk`) |
| **LocalSend (32-bit Skia)** | `LocalSend-1.17.0-android-arm32v7.apk` | Verify via GitHub (`localsend/localsend`) |
| **Odin3** | `Odin3_v3.13.3.zip` (Windows Samsung Flasher) | — |
| **Samloader** | `samloader-v2.2.0-windows-x86_64.zip` | — |

---

## Disclaimer

Flashing custom recoveries and ROMs voids any remaining warranty and carries a risk of data loss or soft-bricking if steps are skipped (especially disabling **Auto Reboot** in Odin or formatting `/data` before first boot). Always verify your exact model (`SM-J700F` / `j7elte`, Exynos 7580) and back up all data before proceeding.
