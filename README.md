# Android tv box to headless linux server (ADB + Termux)
## Overview 
This project documents the transformation of a **locked GO TV Y (SkyworthDigital HP4BA) Android TV box** into a lightweight, low-power headless server running **Termux** and **OpenSSH** without root access.
## Hardware & Environment
* **Device / OEM:** SkyworthDigital `HP4BA` (`HP4BA-GOTV`)
* **Architecture:** `armeabi-v7a` (32-bit ARM)
* **RAM:** 1,917 MB (~2 GB)
* **Remote Access:** ADB over TCP/IP (`:5555`) + OpenSSH (`:8022`)

## Results (Before vs. After Debloating)
By identifying memory-heavy background services and disabling them via `pm disable-user --user 0`, free RAM was doubled before installing the server stack:

| Metric | Before Debloating | After Debloating & Reboot | Improvement |
| :--- | :--- | :--- | :--- |
| **Used RAM** | 1,598 MB | 1,272 MB | **-326 MB** |
| **Free RAM** | 319 MB | 645 MB | **+102% (Doubled)** |
| **Swap Used** | 415 MB | 236 MB | **-179 MB** |

## Steps Taken

### 1. Diagnostics & Bootloader Check
Verified hardware identity and confirmed the device is bootloader-locked (requiring a non-root approach):
```cmd
adb shell getprop ro.boot.flash.locked
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.product.manufacturer
```
### 2. Debloating Non-Essential Services
Disabled background bloatware (voice assistant, recommendations, Chromecast, Play Store, TTS, and OTA updates):
```
adb shell pm disable-user --user 0 com.google.android.katniss
adb shell pm disable-user --user 0 com.android.vending
adb shell pm disable-user --user 0 com.google.android.tvrecommendations
adb shell pm disable-user --user 0 com.google.android.apps.mediashell
adb shell pm disable-user --user 0 com.google.android.tts
adb shell pm disable-user --user 0 com.sdt.ota
```
### 3. Headless Transition (Termux + SSH)
Installed Termux (v0.118.3 armeabi-v7a APK) via adb install
Installed openssh, configured termux-wake-lock to prevent background termination, and enabled SSH access: 
```
pkg update && pkg upgrade -y
pkg install openssh -y
termux-wake-lock
passwd
sshd
```
Connected remotely from Windows:
ssh -p 8022 <user>@<device-ip>
### Troubleshooting Lessons 
ABI Mismatch (INSTALL_FAILED_NO_MATCHING_ABIS): Initially attempted to install the arm64-v8a APK. Verified the box runs 32-bit Android (armeabi-v7a) and switched to the matching release. 
Connection Refused on SSH: Android pauses background apps aggressively; keeping termux-wake-lock active is required for persistent SSH availability. 
