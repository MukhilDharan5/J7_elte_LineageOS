# Step-by-Step Guide: Samsung Galaxy J7 (`SM-J700F` / `j7elte`) — Stock TouchWiz 6.0.1 to LineageOS 18.1 (Android 11)

This is a **complete, standalone replication guide**. You can follow it from start to finish on a Windows PC without any AI/LLM assistance.

> **Important Warnings Before You Start**
> - **Exact Model Only:** This guide is for the **Samsung Galaxy J7 (2015)** Exynos variant **`SM-J700F` (`j7elte`)** already on **Stock Android 6.0.1 (Marshmallow)** bootloader/modem. Do **not** flash `j7elte` files on Snapdragon or 2016/2017 J7 models.
> - **32-bit `arm` Only:** Although the Exynos 7580 CPU is `arm64`, `j7elte` runs **32-bit `arm` (`armv8l`) Android**. Any GApps or APK you install must be **`arm` / `armeabi-v7a`**, never `arm64`.
> - **Full Data Wipe:** Formatting `/data` permanently erases all apps, photos, and internal storage. Back up everything first.
> - **Known Hardware Quirk:** Samsung IMS (**VoLTE / Wi-Fi Calling**) does not work on AOSP/LineageOS ROMs for Exynos Samsung devices of this era.

---

## 1. Prerequisites & Downloads

### On Your Windows PC
1. **Samsung USB Drivers** (so Windows & Odin recognize the phone in Download Mode).
2. **Android Platform Tools (`adb.exe`)**: Extract to e.g. `C:\platform-tools` and open a PowerShell/Command Prompt window there.
3. **Odin3 v3.13.3**: Download and extract `Odin3_v3.13.3.zip`.
4. **TWRP Recovery (`twrp-3.7.0_9-0-j7elte.img`)**:
   - Download from [twrp.me/samsung/samsunggalaxyj7exynos.html](https://twrp.me/samsung/samsunggalaxyj7exynos.html).
   - *Why TWRP instead of LineageOS Recovery?* `Batuhantrkgl`'s LineageOS Recovery is built as `user/release-keys` and rejects third-party zips (like MindTheGapps) with `status 2`. **TWRP 3.7.0_9-0** flashes both the ROM, GApps, and Magisk cleanly.
5. **LineageOS 18.1 ROM (`j7elte`)**:
   - [`lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip`](https://github.com/batuhantrkgl/Releases/releases/download/LineageOS-18.1-30072025-j7elte/lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip)
6. **Optional — Google Apps (32-bit `arm` Android 11)**:
   - [`MindTheGapps-11.0.0-arm-20230922_081034.zip`](https://github.com/MindTheGapps/11.0.0-arm/releases/download/MindTheGapps-11.0.0-arm-20230922_081034/MindTheGapps-11.0.0-arm-20230922_081034.zip)
7. **Optional — Root (`Magisk v30.7`)**:
   - Download `Magisk-v30.7.apk` from `topjohnwu/Magisk` on GitHub, and make a copy renamed to `Magisk-v30.7.zip` for sideloading.

### Verify SHA-256 Checksums (Recommended)
Run in PowerShell before flashing:

```powershell
certutil -hashfile twrp-3.7.0_9-0-j7elte.img SHA256
# Expected: 2514b5d5f39462faf84a0dce5b4d692038d7fd832f7af69679f7b3f20e63d2b8

certutil -hashfile lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip SHA256
# Expected: 3dca05c6b028dd5fe0fe338e502eba2178505fd3f259c718d3ad9b2d469bf9c1
```

### Package TWRP into an Odin-Flashable `.tar`
Odin requires a `.tar` archive containing `recovery.img`. On Windows 10/11 (PowerShell):

```powershell
Copy-Item twrp-3.7.0_9-0-j7elte.img recovery.img
tar -cvf twrp-3.7.0_9-0-j7elte.tar recovery.img
```

---

## 2. Prepare the Phone (Stock TouchWiz Android 6.0.1)

1. **Back up all data** (WhatsApp, photos, downloads) to your PC or an SD card.
2. **Remove all Google accounts** to avoid Factory Reset Protection (FRP):
   - Go to **Settings → Accounts → Google** and remove every Google account.
3. **Enable Developer Options & OEM Unlock**:
   - Go to **Settings → About device → Software info** and tap **Build number** 7 times.
   - Go to **Settings → Developer options**:
     - Turn **OEM unlocking** **ON**.
     - Turn **USB debugging** **ON**.
4. *(Optional sanity check via ADB)* Plug in the USB cable, tap **Allow** on the phone's USB debugging prompt, and run:
   ```powershell
   adb devices
   adb shell getprop ro.product.model       # Should output: SM-J700F
   adb shell getprop ro.build.version.release # Should output: 6.0.1
   ```

---

## 3. Flash TWRP Recovery via Odin3

1. **Boot into Download Mode**:
   - Either run `adb reboot download` from your PC, **OR** power off the phone, hold **Volume Down + Home + Power** until the warning screen appears, then press **Volume Up** to enter **Downloading...** mode.
2. **Open `Odin3 v3.13.3.exe`** on Windows (as Administrator if needed).
   - Confirm one of the `ID:COM` boxes turns **blue** (e.g., `0:[COMx]`).
3. **Configure Odin3 carefully**:
   - Click the **AP** button and select `twrp-3.7.0_9-0-j7elte.tar`.
   - Open the **Options** tab and **UNCHECK `Auto Reboot`**.
     > **CRITICAL:** If `Auto Reboot` is checked, the phone will boot back into Stock TouchWiz and `/system/recovery-from-boot.p` will overwrite TWRP with stock recovery!
4. Click **Start** and wait for the top-left box to turn green and say **`PASS!`** (`All threads completed. (succeed 1 / failed 0)`).

### Boot Directly into TWRP (Battery-Pull Method)
Because `Auto Reboot` was unchecked, the phone stays on the Download Mode screen:
1. **Unplug the USB cable** from the phone.
2. Pop the back cover, **pull the battery out for 2 seconds**, and put it back in.
3. Press and hold **Volume Up + Home** firmly first, then press and hold **Power**.
4. The instant the **Samsung Galaxy J7** logo appears (watch for tiny blue **`RECOVERY BOOTING....`** text at the top-left), **release Power** while continuing to hold **Volume Up + Home** until **TWRP** loads.
5. In TWRP, swipe **Allow Modifications** if prompted.

---

## 4. Format Data & Flash LineageOS 18.1

1. **Format Data (Mandatory)**:
   - In TWRP, tap **Wipe → Format Data**, type `yes`, and confirm.
   - *(Note: If you see `failed to clear BCB message: failed to open /dev/block/platform/13540000.dwmmc0/by-name/OTA: Permission denied`, ignore it—it is a harmless, known SELinux warning on `j7elte`.)*
   - Go back to **Wipe → Advanced Wipe**, check **Dalvik / ART Cache**, **System**, **Data**, and **Cache**, then swipe to wipe.
2. **Start ADB Sideload**:
   - Plug the USB cable back into your PC.
   - In TWRP, go to **Advanced → ADB Sideload** and swipe to start.
3. **Flash LineageOS 18.1 from your PC**:
   ```powershell
   adb sideload lineage-rev-18.1-20250730-UNOFFICIAL-j7elte.zip
   ```
   Wait for it to finish (`Total xfer` / `Done`).

---

## 5. Optional Add-Ons (Choose Before First Boot)

### Option A: Standard Google Apps (MindTheGapps)
If you want Google Play Services and the Play Store:
1. In TWRP, go back to **Advanced → ADB Sideload** and swipe to start.
2. Run on your PC:
   ```powershell
   adb sideload MindTheGapps-11.0.0-arm-20230922_081034.zip
   ```
3. Once done, tap **Reboot System** (if TWRP asks to install the TWRP App, tap **Do Not Install**).

### Option B: Root with Magisk `v30.7` (No GApps / Vanilla)
1. In TWRP, go to **Advanced → ADB Sideload** and swipe to start.
2. Run on your PC:
   ```powershell
   adb sideload Magisk-v30.7.zip
   ```
3. Tap **Reboot System** (tap **Do Not Install** if prompted for the TWRP App).
4. Once booted into LineageOS 18.1, install the Magisk manager APK over ADB:
   ```powershell
   adb install Magisk-v30.7.apk
   ```
   Open the **Magisk** app and tap **OK** if it asks for *"Requires Additional Setup"*, then reboot.

> **Important Warning on Zygisk / Riru / LSPosed (`Linux 3.10.108` Kernel):**
> On `j7elte`'s Linux 3.10 (`zygote32`) kernel, **Zygisk + Vector v2.2**, **Zygisk + LSPosed v1.10.2**, and **Riru v26.1.7 + LSPosed v1.9.2-riru** are known to deadlock `system_server` or bootloop.
> - **Magisk v30.7 root (`su`) works cleanly with 0 modules.**
> - If you ever install a module that causes a bootloop, plug in USB during the boot animation and run:
>   ```powershell
>   adb shell magisk --remove-modules
>   ```
>   (Or trigger Magisk Safe Mode by holding **Volume Down** during boot.)

---

## 6. First Boot & Post-Install Setup

1. First boot into **LineageOS 18.1** takes **3–8 minutes**. Complete or skip the setup wizard.
2. **Enable Developer Options**:
   - **Settings → About phone** → tap **Build number** 7 times.
   - **Settings → System → Developer options** → enable **USB debugging** (and optionally **Wireless debugging** and **Advanced restart**, which adds **Recovery** and **Download** options directly to the Power menu).
3. **Installing LocalSend (`v1.17.0` — Important GPU Note)**:
   - Newer LocalSend releases (`v1.18.2`, `v1.19.0`) use Flutter's **Impeller (OpenGLES)** renderer, which segfaults (`SIGSEGV` in `libflutter.so`) on the J7's Mali-T720 GPU driver.
   - Download and install **`LocalSend-1.17.0-android-arm32v7.apk`** (the latest Skia-based 32-bit release):
     ```powershell
     adb install LocalSend-1.17.0-android-arm32v7.apk
     ```
4. **Verify System & Telemetry (Optional)**:
   - Install **Termux** and run `pkg install fastfetch && fastfetch` to verify:
     - `OS: Android REL 11 armv8l`
     - `Host: samsung SM-J700F`
     - `Kernel: Linux 3.10.108-g2a746c1b`
     - `DE: RQ3A.211001.001 release-keys`

---

## 7. Troubleshooting Reference

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| **Phone boots back into Stock Recovery after Odin `PASS!`** | `Auto Reboot` was left checked, or TouchWiz booted once and ran `/system/recovery-from-boot.p`. | Uncheck `Auto Reboot` in Odin, unplug USB after `PASS!`, pull/reinsert battery, and boot straight to recovery with `Vol Up + Home + Power`. |
| **Odin hangs on `SetupConnection..`** | A prior `samloader` or half-open Download Mode session is still active. | Pull the battery for 2 seconds, reinsert, re-enter Download Mode cleanly, and retry Odin. |
| **Lineage Recovery fails GApps with `status 2` (Signature verification failed)** | `Batuhantrkgl`'s LineageOS Recovery is `user/release-keys` and blocks third-party zips. | Flash **TWRP 3.7.0_9-0** via Odin3 and sideload from TWRP instead. |
| **`failed to clear BCB message ... OTA: Permission denied`** | Harmless SELinux denial on `j7elte` when formatting `/data`. | Ignore it as long as `Formatting /data...` completes. |
| **Bootloop after flashing a Magisk module** | `zygote32` / Linux 3.10 deadlock from Zygisk/Riru/LSPosed. | Connect USB during the boot animation and run `adb shell magisk --remove-modules`. |
| **LocalSend crashes immediately on open** | Flutter Impeller OpenGLES segfault on Mali-T720. | Use **`LocalSend-1.17.0-android-arm32v7.apk`** (Skia renderer). |
