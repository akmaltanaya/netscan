# NetScan

**Local network device scanner — see who's connected to your Wi-Fi/LAN.**

NetScan is a lightweight [Fing](https://www.fing.com/)-like app for **Android** and **Windows**.
It automatically detects the active network, then lists devices: IP address, MAC, vendor, device
name, latency, and open ports.

No ads · No tracking · No internet connection · All data stays on your device.

![NetScan Windows screenshot](screenshot-windows.png)

---

## Features

| Feature | Android | Windows |
| --- | :---: | :---: |
| Automatic network detection (Wi-Fi/Ethernet), subnet & gateway | ✅ | ✅ |
| Parallel ping sweep — a `/24` network finishes in seconds | ✅ | ✅ |
| Devices that block ping are still detected (ARP/neighbour table) | ✅ | ✅ |
| MAC address + **vendor/brand** (IEEE OUI database, 38,900+ prefixes) | ⚠️ ¹ | ✅ |
| Device names via reverse DNS & NetBIOS | ✅ | ✅ |
| Latency (ms) per device | ✅ | ✅ |
| Common port scan + service names (HTTP, HTTPS, SSH, SMB, RDP, Chromecast, printer, Plex, etc.) | ✅ | ✅ |
| Per-device detail panel | ✅ | ✅ |
| Export / copy results to **CSV** | ✅ | ✅ |
| Sort & filter table | — | ✅ |
| Periodic automatic scanning | — | ✅ |
| Open web-server devices directly in the browser | ✅ | ✅ |
| No installer, no extra runtime | APK | single `.exe` file |

¹ On Android 10+ the system restricts ARP table access for regular apps (no root), so other
devices' MAC addresses are often empty. IP, name, latency, and ports still work normally.

---

## Download & install

Download from the [Releases](../../releases/latest) page:

- **Android 7.0+** → [`NetScan-Android.apk`](../../releases/latest/download/NetScan-Android.apk)
- **Windows 10/11** → [`NetScan-Windows.exe`](../../releases/latest/download/NetScan-Windows.exe)

> `.apk` is for Android only, `.exe` is for Windows only. They are separate apps.

### Android

1. Copy `NetScan-Android.apk` to your phone (USB cable, Google Drive, or chat).
2. Open the file and allow **"Install from unknown sources"** if prompted.
3. Connect your phone to the same Wi-Fi as the devices you want to scan.
4. Open the app — scanning starts automatically.

Full guide: [`README-Android.md`](README-Android.md)

### Windows

1. Copy `NetScan-Windows.exe` to your PC (anywhere is fine, no installer needed).
2. Double-click to run. If SmartScreen appears, choose
   **More info → Run anyway** (the exe is not digitally signed).
3. Click **Scan** or press **F5**.

Full guide: [`README-Windows.md`](README-Windows.md)

---

## Quick usage

1. Connect your device to the network you want to scan.
2. Run NetScan — the device list appears automatically.
3. Tap/click a row to see details (name, MAC, vendor, open ports).
4. Use **Export CSV** or **Copy** to save the results.

**Shortcuts (Windows):** `F5` scan · `Esc` stop · `Ctrl+F` find · `Ctrl+S` export.

---

## How it works

1. **Ping sweep** the whole subnet (500 ms timeout, many parallel threads) to trigger ARP resolution.
2. **Read the ARP/neighbour table** (`/proc/net/arp`, `ip neigh`, `arp -a`, `GetIpNetTable`) — devices
   that block ICMP are still detected, along with their MAC address.
3. **Details**: reverse DNS + NetBIOS for device names, then short TCP connections to common ports.
4. **MAC vendor** is matched against a compressed OUI database embedded in the app.

The app only **reads** network information; it doesn't change any configuration and doesn't send
data to the internet.

---

## Known limitations

- **Client/AP isolation** (common on public, guest, or office Wi-Fi) makes other devices invisible
  even on the same SSID.
- **Ping blocked** — devices (especially iPhones and Windows machines with strict firewalls) still
  appear with "No ping" status as long as they're in the ARP table.
- **Device names** only appear if the local router/DNS provides reverse DNS or the device answers
  NetBIOS.
- **Active VPN** may make the detected subnet not the actual Wi-Fi network.
- **Android 10+** restricts MAC address access for other devices without root (see note ¹).
- Networks larger than ±2046 hosts are partially scanned (safety limit).

---

## Build from source

Both apps can be rebuilt without a heavy IDE.

**Android** — requires JDK 17 + Android SDK (downloaded automatically by the script):

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScanAndroid\build.ps1
```

**Windows** — just the built-in Windows C# compiler (`csc.exe`):

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScan\build.ps1
```

Toolchain details, project structure, and asset generation are in
[`README-Android.md`](README-Android.md) and [`README-Windows.md`](README-Windows.md).

---

## Privacy

NetScan has no ads, collects no telemetry, and does not contact any internet server.
All scanning happens on your local network.

## Attribution

- OUI/vendor data: IEEE MA-L, distributed via
  [nmap-mac-prefixes](https://github.com/nmap/nmap/blob/master/nmap-mac-prefixes).
- Icons are generated programmatically (no third-party assets).

## License

Released under the [MIT License](LICENSE).

## Disclaimer

Use NetScan only on networks you own or have permission to audit.
Unauthorized network scanning may be illegal in some jurisdictions.

---

Created November 2026 · NetScan v1.0
