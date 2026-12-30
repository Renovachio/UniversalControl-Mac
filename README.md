# Universal Remote for Mac

A privacy-first menu-bar app that lets your iPhone or iPad control your Mac: trackpad, keyboard, media and presentation controls. It works over your local network, or your own Tailscale network. There's no account and no cloud, and every session is paired with your approval and encrypted end to end.

**[Download the latest release](https://github.com/Renovachio/UniversalControl-Mac/releases/latest)**

## Requirements

- macOS 15 or later (Apple Silicon or Intel)
- The Universal Remote app on an iPhone or iPad (iOS/iPadOS 18+), on the same Wi-Fi network

## Install

1. Download `UniversalRemoteAgent-<version>.dmg` from [Releases](https://github.com/Renovachio/UniversalControl-Mac/releases).
2. Open it and drag **Universal Remote Agent** into **Applications**.
3. Launch it. A remote icon appears in the menu bar.

The app is signed with a Developer ID certificate and notarized by Apple.

## First run

1. **Allow Local Network** when macOS asks. This lets your iPhone find the Mac automatically. Without it, you can still connect by IP address.
2. **Grant Accessibility.** Click the menu-bar icon, then **Open Accessibility Settings**, and turn on *Universal Remote Agent*. macOS needs this permission before the app can move the pointer and type. The menu shows the permission state live.
3. **Pair your iPhone or iPad.** Open Universal Remote on it and tap your Mac under **Devices ▸ Nearby**. If it isn't listed, use **Add by IP address…** with the address and port shown in the menu (default **52410**).
4. A 6-digit code appears on **both** screens. If they match, approve on both devices.

After that, the phone reconnects automatically. You don't need to pair again.

## What you can do from your phone

**Trackpad**
- Move with one finger, with acceleration and a precision mode.
- Tap to click and double-tap to double-click.
- Two-finger tap for right-click, and middle click.
- Two-finger scroll, natural or inverted, with momentum.
- Touch and hold to drag, with drag lock.
- Three- and four-finger swipes for Spaces, Mission Control and App Exposé.
- Left-handed layout.

**Keyboard**
- Live typing.
- Compose and send for multiline text, emoji and CJK.
- Special and navigation keys, F1–F12 and a numeric keypad.
- Sticky or locked modifiers, and keyboard shortcuts.

**Remote**
- Media and volume, plus display brightness.
- Presentation controls.
- App switcher, app launch, Mission Control, Spaces and Spotlight.
- Window actions and screenshots.
- Lock, display sleep and sleep.
- Log out, restart and shut down. These are off by default, turned on in the menu, and always ask for confirmation.

**Screen and sound** (off until you turn on **Allow screen preview** and **Allow sound** in the menu)
- See the Mac's screen, and click and drag directly on the picture.
- Show a single open window, resized to fit the phone, then put back.
- Hear the Mac's sound on your iPhone or iPad.

## Permissions

| Permission | Why | If missing |
|---|---|---|
| Accessibility | Send pointer and keyboard events | The phone shows exactly what to enable |
| Local Network | Be discoverable over Bonjour | Connect by IP address instead |
| Screen & System Audio Recording | Only for the optional screen view and sound. Off by default | Other controls still work |
| Automation ▸ loginwindow | Only for log out, restart and shut down. Off by default | Those commands report the missing permission |

macOS never allows remote input on the lock screen, the login window or in password fields (Secure Input). The app tells you when that's why typing didn't work.

## Privacy and security

- **Your own network.** The apps connect to your own devices over your local network. If you use Tailscale on both devices, they can also connect through your own Tailscale network, and you can turn this off in either app. Traffic is end-to-end encrypted and mutually authenticated. There are no servers of ours, no accounts and no analytics.
- **Approval-based pairing.** Each new device must be approved on the Mac after you compare a 6-digit code.
- **Encrypted and authenticated.** Every session uses the Noise XX handshake with keys pinned per device. Device identities are stored in the Keychain.
- **You stay in control.** You can revoke any paired device, or use **Disconnect All**, from the menu. If the connection drops, any held keys and buttons are released automatically.

## Troubleshooting

| Problem | Fix |
|---|---|
| Mac doesn't appear on the phone | Allow Local Network for the app (System Settings ▸ Privacy & Security ▸ Local Network). Check both devices are on the same Wi-Fi network and that it isn't a guest network. Or use Add by IP |
| No Wi-Fi network available | Switch Wi-Fi **on** on both devices (it doesn't need to be joined to a network) and keep them close. They connect directly over peer-to-peer Wi-Fi |
| "Can't reach the computer" | Check the app is running and nothing (firewall, Wi-Fi client isolation) is blocking TCP port 52410 |
| Pointer doesn't move | Grant Accessibility. After an update, turn it off and on again if needed |
| A key or button seems stuck | Tap **Release** on the phone. The Mac also releases everything if the connection drops |
| Typing does nothing in a password field | This is expected. macOS Secure Input blocks it |

## Uninstall

Quit the app from its menu, then move **Universal Remote Agent** from Applications to the Trash. To remove its permissions, delete it from System Settings ▸ Privacy & Security ▸ Accessibility (and from Local Network).
