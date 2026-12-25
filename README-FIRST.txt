NetScan v1.0 — Local Network Device Scanner
================================================

Contents of this folder:

1. NetScan-Android.apk    -> for Android phones/tablets (7.0 and up)
2. NetScan-Windows.exe    -> for Windows 10/11 laptops/PCs
3. README-Android.md      -> how to use on a phone
4. README-Windows.md      -> how to use on a PC
5. screenshot-windows.png -> Windows app screenshot

HOW TO INSTALL ON A PHONE
-------------------------
1. Send NetScan-Android.apk to your phone (WhatsApp, Google Drive, USB cable, etc.).
2. Open the file, then allow "Install from unknown sources" if prompted.
3. Connect your phone to the same Wi-Fi as the devices you want to scan.
4. Open the NetScan app; scanning starts automatically.

HOW TO USE ON A PC
------------------
1. Copy NetScan-Windows.exe to your PC (anywhere is fine, no installer needed).
2. Double-click to run. If a SmartScreen warning appears,
   choose "More info" -> "Run anyway" (the app is not digitally signed).
3. Click the Scan button (or press F5).

IMPORTANT NOTES
---------------
- These are two different apps: .apk is for Android only, .exe is for Windows only.
  The .exe file CANNOT be installed on a phone, and the .apk cannot run on a PC.
- On Android 10 and above, other devices' MAC addresses generally cannot be read
  by regular apps (system limitation, no root). The app still shows
  IP, device name, latency, and open ports.
- Devices that block ping are still detected and marked "No ping".
- The app only reads the local network; it does not send data to the internet.

Created: November 2026
