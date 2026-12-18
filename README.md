# Android TV Box to Headless Linux Server (ADB + Termux)

## Overview
This project documents the transformation of a locked **GO710FR (SkyworthDigital HP4BA)** Android TV box into a lightweight, low-power headless server running **Termux** and **OpenSSH** without root access.

The goal is to maximize limited hardware resources (~2 GB RAM) on a bootloader-locked production device (`ro.boot.flash.locked=1`, `green` verified boot state) using safe ADB debloating, PowerShell automation, and remote CLI management.

---

## The Impact: Stock Android TV vs. Headless Linux Server

| Metric | Before (Stock Android TV) | After (Headless + Debloat) | Real-World Impact |
| :--- | :---: | :---: | :--- |
| **Available RAM** | `319 MB` | **`1,035 MB`** | **+224% (Over 3x more!)** |
| **Swap Usage** | `415 MB` | **`68 MB`** | **-84% memory pressure** |
| **Active RAM Used** | `1,598 MB` | **`766 MB`** | **-832 MB freed up** |
| **UI & Animations** | Full Launcher + GMS | **Disabled (0x scale)** | Zero wasted CPU cycles |
| **Free Storage** | Bloated | **`22 GB` free (8% used)** | **Ready for lightweight services** |

### Quick Visual Breakdown (RAM)
* **Before:** `████████████████░░░░` **83% Used** (`319 MB` left)
* **After:**  `████████░░░░░░░░░░░░` **40% Used** (`1,035 MB` available)

---

## Hardware & Environment Specifications
Verified via ADB and Termux:
* **Model / OEM:** `GO710FR` / SkyworthDigital `HP4BA` (`HP4BA-GOTV`)
* **OS & Kernel:** Android `14` | `Linux 5.15.170-android14-11` (`armeabi-v7a`, 32-bit userspace)
* **CPU:** 4-Core `ARMv8 Processor rev 0 (v8l)` (`nproc: 4`)
* **RAM:** `1,917 MB` total (`1,035 MB` available including reclaimable cache after optimization)
* **Swap:** `767 MB` total (`698 MB` free / `68 MB` used)
* **Storage (`/data/user/0`):** `24 GB` total (`22 GB` available — 8% used)
* **Display Scaling (ADB):** Adjusted from `320` DPI (physical) to `250` DPI for better terminal readability
* **Remote Access:** ADB over Wireless Debugging (`:5555`) + OpenSSH (`:8022`)

---

## Optimization Steps

### Phase 1: Diagnostics & Basic Debloating (CMD)
Verified hardware properties and disabled non-essential background services (voice assistant, recommendations, Chromecast, TTS, Play Store):
```cmd
adb shell getprop ro.boot.flash.locked
adb shell getprop ro.boot.verifiedbootstate
adb shell pm disable-user --user 0 com.google.android.katniss
adb shell pm disable-user --user 0 com.android.vending
adb shell pm disable-user --user 0 com.google.android.tvrecommendations
adb shell pm disable-user --user 0 com.google.android.apps.mediashell
adb shell pm disable-user --user 0 com.google.android.tts
```

### Phase 2: Headless Mode & UI Optimization (CMD)
Disabled the launcher, Google Play Services (`gms`), on-screen keyboard, and system animations to squeeze out maximum performance:
```cmd
adb shell pm disable-user --user 0 com.google.android.gms
adb shell pm disable-user --user 0 com.klevico.monet
adb shell pm disable-user --user 0 com.google.android.inputmethod.latin
adb shell pm disable-user --user 0 com.stremio.one
adb shell pm disable-user --user 0 com.google.android.tungsten.setupwraith
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
adb shell wm density 250
adb reboot
```

### Phase 3: Deep Debloat via PowerShell (`--user 0` Uninstall)
Because the bootloader is locked, packages cannot be physically deleted from `/system`. Instead, they were uninstalled for the primary user (`--user 0`) to prevent them from running while remaining fully recoverable:

1. **Audit disabled packages with APK paths:**
```powershell
adb shell pm list packages -d -f
```

2. **Batch uninstall 8 content & gaming apps (`MyStream`, `i24NEWS`, `FreeTV`, `Netflix`, `Prime Video`, `YouTube`, `YouTube Music`, `Google Play Games`):**
```powershell
"com.easternpeak.shopi","tv.accedo.ott.flow.i24news","tv.freetv.androidtv","com.netflix.ninja","com.amazon.amazonvideo.livingroom","com.google.android.youtube.tvmusic","com.google.android.youtube.tv","com.google.
