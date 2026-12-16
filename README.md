# Zero Cast

Zero Cast is a local device-to-device sharing and screen-casting app for Android and Windows. Cast a screen, move files over a nearby Wi-Fi network, discover trusted devices, and manage sessions without uploading shared files to a remote server.

> Documentation-only repository. This repository does not contain the Zero Cast source code.

## Get Zero Cast

- **Android APK and Windows app:** Use the official website download section: https://www.getzerocast.site/#download
- **Android Early Access:** Apply/join the Zero Cast early-access test through Google Play: https://play.google.com/store/apps/details?id=com.buildscalestudio.zerocast

The Google Play link is for the early-access testing campaign and tester enrollment. The official Android APK and Windows package are provided through the website download section.

## What you can do

- Cast an Android screen to another supported device.
- Connect Android and Windows devices on the same local network.
- Send and receive files with transfer progress and history.
- Pair devices with QR codes or nearby-device discovery.
- Use 2.4 GHz or 5 GHz Wi-Fi where the device and network support it.
- Start, stop, and manage sharing sessions from the app.
- Request remote control on supported Android devices after reviewing the accessibility disclosure.

## Quick start

1. Install Zero Cast from the official website on the Android or Windows devices you own or are authorized to use.
2. Put the devices on the same Wi-Fi network. For best results, avoid guest networks that block device-to-device traffic.
3. Open Zero Cast on both devices.
4. Use **Discovery** to find a nearby device, or use **Receive** to create a QR code for pairing.
5. On Android, accept the requested network, screen-capture, notification, or accessibility permissions only when you understand why they are needed.
6. Start the cast or file transfer, then stop the session when finished.

## Guides

- [Android guide](docs/android-guide.md)
- [Windows guide](docs/windows-guide.md)
- [Screen casting](docs/screen-casting.md)
- [File sharing](docs/file-sharing.md)
- [Remote control and accessibility](docs/remote-control.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Privacy and security](docs/privacy.md)

## Screenshots

![Zero Cast feature graphic](docs/images/feature-graphic.jpeg)

| Nearby discovery | Sharing screen | File transfer |
| --- | --- | --- |
| ![Nearby device discovery](docs/images/android-discovery.png) | ![Sharing screen](docs/images/sharing-screen.png) | ![File transfer](docs/images/file-transfer.png) |

| Remote controls | Device settings | Connection status |
| --- | --- | --- |
| ![Remote controls](docs/images/remote-controls.png) | ![Device settings](docs/images/device-settings.png) | ![Connection status](docs/images/connection-status.png) |

The screenshots are the latest Play Store-ready captures from the current Android build. The UI and available features may vary by Android version, Windows version, hardware, network, and permissions.

## Report a problem

Open a GitHub issue with:

- Android model and Android version
- Windows version, if Windows is involved
- Zero Cast version
- Feature being tested
- Expected result and actual result
- Steps to reproduce
- Screenshot or screen recording, with private data removed

Only share files and connect to devices that you own or have permission to access.

## License

This repository contains documentation and product media for Zero Cast. It is not a source-code license. See the project owner's terms before reusing the app name, logo, screenshots, or other media.
