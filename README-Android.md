# NetScan Android — Network Device Scanner (APK)

The Android version of NetScan: see which devices are connected to the same Wi-Fi —
IP address, MAC, vendor, device name, latency, and open ports.

Ready-to-install build: **`dist\NetScan.apk`** (± 414 KB, Android 7.0+).

## Features

- Automatic detection of the active Wi-Fi/Ethernet network with its subnet and gateway.
- Parallel scanning (32 ping threads) — a `/24` network usually finishes in a few seconds.
- Devices that block ping are still detected via the ARP/neighbour table and marked "No ping".
- MAC + **vendor** from the IEEE OUI database (38,900+ prefixes, embedded in the APK).
- Device names via reverse DNS **and** NetBIOS (many Windows/NAS devices have no reverse DNS).
- Open common ports + their service names (HTTP, HTTPS, SSH, SMB, Chromecast, printer, Plex, etc.).
- Per-device detail panel, **Open** button for devices with a web server.
- Export/copy results in CSV format (`;`-separated, ready to open in Excel).
- Large subnets (`/8` … `/16`) are narrowed to a maximum window of 1022 addresses around the phone,
  so scanning stays fast and doesn't burden the network.
- No ads, no tracking, no internet connection — all data stays on the phone.

## How to use

1. Copy `dist\NetScan.apk` to your phone (USB cable, Google Drive, or chat).
2. Open the file and allow **"Install from unknown sources"** if prompted.
3. Connect your phone to the same Wi-Fi as the devices you want to scan.
4. The app starts scanning as soon as it opens; press **Scan** to run again or **Stop** to stop.
5. Tap a device row to see details; press and hold to copy its IP.
6. **Copy** / **Share** sends the results as CSV text.

## Important notes

- **MAC addresses on Android 10+.** Android has restricted access to `/proc/net/arp` since Android 10.
  The app tries several sources (`/proc/net/arp`, `ip neigh show`, `arp -an`). If all of them are
  blocked, the MAC column will be empty and the scan status will let you know. This is a system
  limitation, not an app bug — the app does not use root.
- **Ping may be blocked.** Many devices (especially iPhones and Windows machines with strict
  firewalls) don't answer ping. Such devices still appear with "No ping" status as long as they're
  still in the ARP table.
- **Device names** only appear if the local router/DNS provides reverse DNS or the device answers
  NetBIOS. NetBIOS queries are limited to the first 32 hosts per scan to keep it fast.
- **Active VPN** may make the detected subnet not the actual Wi-Fi network. Turn off the VPN if the
  scan results look odd.
- Networks with **client isolation** (common on public/office Wi-Fi) will not show other devices,
  even if both are connected to the same SSID.

## App permissions

| Permission | Reason |
| --- | --- |
| `INTERNET` | Ping, TCP connections to device ports, and NetBIOS queries (all local network only). |
| `ACCESS_NETWORK_STATE` | Read the active network, subnet, and gateway. |
| `ACCESS_WIFI_STATE` | Determine whether the active connection is Wi-Fi. |

## Build from source

No Android Studio or Gradle needed. The script uses JDK 17 + Android SDK platform 33 +
build-tools 33.0.2, downloaded automatically (one time, ± 310 MB) to
`%LOCALAPPDATA%\NetScanAndroid`.

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScanAndroid\build.ps1
```

Output: `NetScanAndroid\dist\NetScan.apk`.

`build.ps1` calls `tools\setup-sdk.ps1` itself if the toolchain isn't there yet. To set up the
toolchain without building the APK:

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScanAndroid\tools\setup-sdk.ps1
```

All downloads are verified with checksums (SHA-256 for the JDK, SHA-1 for the SDK) and the script
is safe to run repeatedly. Tools are invoked directly (`aapt2`, `javac`, `d8`, `zipalign`,
`apksigner`), not through `d8.bat`/`apksigner.bat`, which are incompatible with JDK 9+.

The APK is signed with a local keystore `keystore\netscan.jks` that is created automatically on the
first build. Keep that file if you want to release updates — an APK signed with a different key
cannot overwrite an existing installation.

Regenerate launcher icons (optional):

```powershell
powershell -ExecutionPolicy Bypass -File .\NetScanAndroid\tools\make-icons.ps1
```

## Project structure

```
NetScanAndroid/
├─ app/
│  ├─ AndroidManifest.xml
│  ├─ assets/oui.csv.gz        MAC vendor database (gzip)
│  ├─ java/com/netscan/app/
│  │  ├─ MainActivity.java     UI, detail dialog, CSV copy/share
│  │  ├─ DeviceAdapter.java    device list
│  │  ├─ Scanner.java          ping sweep, details, port scan
│  │  ├─ ArpTable.java         ARP table from 3 sources + own MAC
│  │  ├─ NetbiosName.java      NetBIOS name query (NBSTAT)
│  │  ├─ NetInfo.java          active network, subnet, gateway
│  │  ├─ Subnet.java           subnet calculation (pure Java)
│  │  ├─ Device.java           device model
│  │  └─ OuiDb.java            MAC vendor lookup
│  └─ res/                     layouts, drawables, colors, strings
├─ tools/
│  ├─ setup-sdk.ps1            download & set up JDK + Android SDK
│  └─ make-icons.ps1           launcher PNG icons
├─ build.ps1                   compile + sign -> dist/NetScan.apk
└─ dist/                       build output
```

## Attribution

- OUI/vendor data: IEEE MA-L, distributed via
  [nmap-mac-prefixes](https://github.com/nmap/nmap/blob/master/nmap-mac-prefixes).
- Icons are generated programmatically (no third-party assets).
