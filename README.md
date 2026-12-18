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
