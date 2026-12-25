# NetScan — IP & Network Device Scanner for Windows

A lightweight desktop app (similar to **Fing**) to see which devices are connected to the local
network: IP address, MAC, vendor, device name, latency, and open ports.

A single `NetScan.exe` file, no installer, no extra runtime (uses .NET Framework 4.x, which is
already available on Windows 10/11).

## Features

- Automatic detection of the active network adapter (Wi-Fi/Ethernet) and its subnet.
- Fast scanning: ping sweep + ARP table, usually **2–5 seconds** for a /24 network.
- Shows devices that block ping (still detected via ARP) with a special status.
- MAC address + **vendor/brand** from the IEEE OUI database (38,900+ prefixes, embedded in the exe).
- Device names (reverse DNS), latency (ms), and open common ports + their service names
  (HTTP, HTTPS, SSH, RDP, SMB, Chromecast, printer, etc.).
- Table can be **sorted** (click a header; the IP column sorts numerically) and **filtered**
  (IP / name / MAC / vendor).
- Per-device detail panel, **CSV** export, copy to clipboard.
- Right-click menu: copy IP/MAC, continuous ping, open in browser.
- Automatic scanning every 45 seconds (optional), Stop button (Esc).
- Indonesian-language interface, DPI-aware, embedded app icon.

## How to use

1. Run `dist\NetScan.exe`.
2. Pick the adapter/network from the dropdown (default: the adapter that has a gateway).
3. Click **Scan** (or press **F5**).
4. Click a device row to see details in the bottom panel.
5. **Export CSV** to save results; **Copy** to copy the table to the clipboard.

Shortcuts: `F5` scan, `Esc` stop, `Ctrl+F` find, `Ctrl+S` export.

Command-line mode: `NetScan.exe /scan` starts scanning as soon as the app opens.

## How it works

1. **Ping sweep** the whole subnet (500 ms timeout, many parallel threads) to trigger ARP resolution.
2. **Read the Windows ARP table** (`GetIpNetTable`), so devices that block ICMP are still detected
   along with their MAC addresses.
3. **Details**: reverse DNS for responding devices, then short TCP connections to 21 common ports
   to discover open services.
4. **MAC vendor** is matched against a compressed OUI database embedded in the exe.

The app only reads network information; it doesn't change any configuration.

## Limitations

- Devices with **client/AP isolation** (e.g. guest Wi-Fi) will not be visible.
- A device's firewall may block ping/ports, resulting in "No ping" status and an empty port list —
  the device still appears because of ARP.
- Networks larger than 2046 hosts are partially scanned (safety limit).
- Requires .NET Framework 4.8 (standard on Windows 10/11). On older Windows, install .NET
  Framework 4.8 first.
- The exe is not digitally signed. If SmartScreen appears, choose **More info → Run anyway**
  (the source code is in the `src` folder and can be rebuilt yourself).
- Device names only appear if the local router/DNS provides reverse DNS.

## Android version

There is also an Android version (APK) with equivalent features in the
[`NetScanAndroid`](../NetScanAndroid/README.md) folder:
`powershell -ExecutionPolicy Bypass -File .\NetScanAndroid\build.ps1`.

## Build from source

No SDK installation needed: the built-in Windows C# compiler
(`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`) is used to produce the exe.

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScan\build.ps1
```

Output: `NetScan\dist\NetScan.exe`.

Regenerate assets (optional):

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScan\tools\make-oui.ps1    # vendor database
powershell -ExecutionPolicy Bypass -File .\NetScan\tools\make-icon.ps1   # app icon
```

## Project structure

```
NetScan/
├─ src/                 C# code (WinForms, .NET Framework 4.x)
│  ├─ Program.cs        entry point + /scan mode
│  ├─ MainForm.cs       UI & layout
│  ├─ MainForm.Actions.cs  scan flow, filter, export, menu
│  ├─ ScanEngine.cs     ping sweep, ARP, DNS, port scan
│  ├─ AdapterInfo.cs    adapter & subnet enumeration
│  ├─ Device.cs         device model
│  ├─ OuiLookup.cs      MAC vendor lookup
│  └─ SortableBindingList.cs
├─ assets/              icons, manifest, OUI database (gz)
├─ tools/               asset generator scripts + smoke test
├─ build.ps1            compile to dist/NetScan.exe
└─ dist/                build output
```

## Attribution

- OUI/vendor data: IEEE MA-L, distributed via
  [nmap-mac-prefixes](https://github.com/nmap/nmap/blob/master/nmap-mac-prefixes).
- Icons are generated programmatically (no third-party assets).
