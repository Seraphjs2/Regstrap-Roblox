# Regstrap

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Roblox](https://img.shields.io/badge/Roblox-Supported-black?logo=roblox&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-Rich%20Presence-5865F2?logo=discord&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.0-7F52FF?logo=kotlin&logoColor=white)
![Min SDK](https://img.shields.io/badge/Min%20SDK-26-orange)
![Downloads](https://img.shields.io/github/downloads/Seraphjs2/Regstrap-Roblox/total)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-Proprietary-red)

Regstrap is an Android companion app for Roblox that automatically detects when you join a Roblox server and provides useful information such as server region and ping. It also integrates with Discord Rich Presence, allowing your friends to see that you're playing Roblox with Regstrap, even on Android.

## Features

- 🎮 Automatic Roblox detection
- 🌍 Server region detection
- 📶 Real-time ping monitoring
- 💬 Optional Discord Rich Presence integration
- ⚡ Lightweight and optimized
- 📱 Designed exclusively for Android

## Requirements

### Minimum
- Android 8.0 (API 26) or later
- 3 GB RAM
- Quad-core processor

### Recommended
- Android 10 or later
- 4 GB RAM or more
- Snapdragon 680 / Helio G85 / Dimensity 700 or better

## Installation

1. Download the latest APK from the **Releases** section.
2. Install the APK.
3. A Google Play Protect notification will appear. If this notification appears, tap "More details" and then "Install anyway". Regstrap is a secure application; we do not collect data or share it with third parties.
4. Grant the required permissions.
5. *(Optional)* Connect your Discord account to enable Rich Presence.
6. Launch Roblox.

## Permissions

Regstrap only requests the permissions required for its core features.

| Permission | Why it's needed |
|------------|-----------------|
| **Usage Access** | Detects when Roblox is launched or closed so Regstrap can start or stop automatically. |
| **Notification Permission** | Displays service status, connection information, and important notifications while Regstrap is running. |
| **VPN Service** | Creates a **local VPN** to detect the Roblox server you're connected to, measure ping, and determine the server region. **No internet traffic is routed through external servers, collected, or transmitted. Everything is processed locally on your device.** |
| **Ignore Battery Optimizations** *(Recommended)* | Helps prevent Android from stopping Regstrap in the background, ensuring reliable detection while playing. |

## Privacy

Your privacy is important.

- Regstrap **does not** route your internet traffic through external servers.
- Regstrap **does not** collect or store your browsing activity.
- Server information is processed **locally** on your device.
- Discord authentication is **optional** and is only used to enable Discord Rich Presence.

## License

This project is proprietary. All rights reserved.