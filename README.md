# 4MBatteryTray

A lightweight, open-source Windows system tray utility that monitors live Bluetooth Low Energy (BLE) battery percentages using the standard GATT Battery Service (`0x180F`) and Battery Level Characteristic (`0x2A19`), defaulting to the **Microsoft Modern Mobile Mouse** while supporting other paired BLE battery devices.

🌐 **Live Landing Page & Interactive Preview:** [https://cank1906.github.io/4MBatteryTray/](https://cank1906.github.io/4MBatteryTray/)  
⬇️ **Direct Download (v3.1 Windows x64):** [4MBatteryTray.exe](https://github.com/CanK1906/4MBatteryTray/releases/download/v3.1/4MBatteryTray.exe)

---

## Features

- **Dynamic System Tray Icon:** Displays the current battery percentage directly in a color-coded Windows tray icon with detailed status, active retry timing, and rough remaining battery life on hover and click.
- **Battery Drain History Logging & CSV Export:** Logs BLE battery readings (timestamp, device ID/name, percentage, and active battery cycle start) to `%AppData%\4MBatteryTray\battery-history.jsonl` (up to 5,000 entries, with immediate logging on changes and 60-minute unchanged heartbeats) and exports history to CSV under **Battery Stats → Export History to CSV...**.
- **Battery Replacement Counter & Age Tracking:** Tracks how long the current battery cell has been in use (`Cell #N: X.Xd`) under **Battery Stats** and lets you reset the cycle via **New Battery Installed (Reset Counter)** in `%AppData%\4MBatteryTray\settings.json`.
- **Rough Remaining Battery Life Estimate:** Calculates an approximate remaining duration (`~Xd (rough)` or `~Xh (rough)`) from observed drain within the current cycle (requiring at least `6 hours` and a `5%` drop, and resetting the window on `>=15%` upward rebound jumps), displaying it under **Battery Stats** and in the tray tooltip.
- **Wake-up Auto Refresh:** Automatically refreshes the battery status shortly after Windows resumes from sleep (`PowerModes.Resume`) and resets backoff state.
- **Exponential Backoff & Retry Visibility:** Gradually increases retry intervals (`15s` → `30s` → `60s` → `120s` → `300s`, capped by your configured refresh interval) when the device is sleeping or disconnected, showing `Retry in Xs (backoff)` directly in the tray menu and tooltip.
- **Multi-Device BLE Selection:** Browse paired BLE devices under **Settings → BLE Device**, keeping **Auto (Modern Mobile Mouse first)** as default or saving a specific device ID in `%AppData%\4MBatteryTray\settings.json`.
- **Smart Low-Battery Alerts:** Configurable warning thresholds (`10%`, `15%`, `20%`, `25%`) with `+5%` recovery hysteresis to prevent repetitive notifications.
- **Configurable Refresh Intervals:** Supports `1 min`, `5 min`, `15 min`, and `30 min` polling intervals saved locally in `%AppData%\4MBatteryTray\settings.json`.
- **Optional Windows Startup:** Easily toggle auto-start via `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
- **Single-File Portable Executable:** Distributed as a self-contained single `.exe` built for `net10.0-windows10.0.22621.0` (`win-x64`) with no installer required.

---

## Requirements & How to Run

- **OS:** Windows 10 / Windows 11 (`x64`) with Bluetooth Low Energy (BLE) support
- **Device:** Microsoft Modern Mobile Mouse (or another paired BLE device supporting GATT Battery Service `0x180F`) paired via Windows Bluetooth settings

1. Download `4MBatteryTray.exe` from the [v3.1 Release](https://github.com/CanK1906/4MBatteryTray/releases/tag/v3.1).
2. Run `4MBatteryTray.exe` directly.
3. If Windows SmartScreen appears on first launch (since the binary is not signed with a commercial certificate), click **More info** → **Run anyway**.

---

## Release Integrity (SHA256)

Verify the `v3.1` executable in PowerShell using `Get-FileHash .\4MBatteryTray.exe -Algorithm SHA256`:

    A338D2F5D2CC4257F18A19420B50CAAB5DEA2942A8BAEBF392FA58743702E13C

---

## Disclaimer & Trademark Notice

`4MBatteryTray` is an independent, community-developed open-source utility and is **not** affiliated with, endorsed, sponsored, or supported by Microsoft Corporation. "Microsoft" and "Modern Mobile Mouse" are trademarks of Microsoft Corporation.

Released under the [MIT License](LICENSE).