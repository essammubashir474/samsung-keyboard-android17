# Samsung Keyboard for non-Samsung phones (Android 17)

Samsung Keyboard, Keys Cafe and Theme Park for phones that are not made by Samsung, with the clipboard, Keys Cafe and privacy problems of the original port fixed.

**Fixes and Android 17 build by Essam.**
Based on the original port by [Tsifrokayf](https://github.com/Tsifrokayf/samsung-keyboard-port).

All three apps install and run on Android 17. Tested on an Honor Win2 (MagicOS 11, Android 17). No root needed.

## Download

Get the three APKs from the [latest release](../../releases/latest).

| App | File | Version |
|---|---|---|
| Samsung Keyboard | `SamsungKeyboard-port-v2.apk` | 5.9.40.48 |
| Keys Cafe | `KeysCafe-port-v2.apk` | 1.7.00.13 |
| Theme Park | `ThemePark-port-v2.apk` | 1.1.02.2 |

## Screenshots

| Keys Cafe theme on the keyboard | Images in the clipboard |
|---|---|
| ![Keyboard with a Keys Cafe colour theme](screenshots/keyboard-keys-cafe-theme.jpg) | ![Clipboard panel showing copied images as thumbnails](screenshots/clipboard-images.jpg) |

| Keys Cafe | Style your own keyboard | Make your own keyboard | Keyboard game |
|---|---|---|---|
| ![Keys Cafe home](screenshots/keys-cafe-home.jpg) | ![Colour themes](screenshots/keys-cafe-style.jpg) | ![Layout preview](screenshots/keys-cafe-layout.jpg) | ![Word Rain game](screenshots/keys-cafe-game.jpg) |

## What is fixed

- **Images in the clipboard.** A copied picture or screenshot now shows as a thumbnail in the keyboard's clipboard and is inserted when you tap it, in apps that accept images. The original port showed it as garbage text (`ExifMM*...`).
- **Keys Cafe no longer crashes.** Turning on "Make your own keyboard" or "Style your own keyboard" crashed the app on non-Samsung phones. Both switches now work, with no ADB command and no special permission.
- **Key presses are no longer written to the system log.** The original port had the keyboard's debug logging forced on, which logged every key you typed.
- **"Advanced keyboard setting" is in English again.**

Also working: custom layouts and the layout editor, colour themes, key effects, touch sounds, both typing games, and a separate key sound volume slider (Keyboard settings → Swipe, touch, and feedback → Touch feedback).

![Key sound volume slider](screenshots/key-sound-volume.jpg)

## Install

1. If the original port is installed, uninstall its Theme Park, Keys Cafe and Samsung Keyboard first. These builds use a different signing key and cannot update it in place.
2. Install Samsung Keyboard, then Keys Cafe, then Theme Park. All three are signed with the same key and need each other's signature, so install all three from this release.
3. Enable Samsung Keyboard in your phone's keyboard settings and select it.

Optional: to use "Save screenshots to clipboard", give Samsung Keyboard the Photos and videos permission in App info, then turn the switch on in the keyboard settings.

## Known limitations

- Keys Cafe → My Sticker: you can create a sticker set, but installing it into the keyboard does not work. That step needs Samsung's Sticker Center app, which other phones do not have.
- Galaxy AI features and the voice input key are not available.
- Tested on one phone only. Other phones and Android versions are untested.
- The "Check for updates" button inside the apps still points at the original port's repository.

## Privacy

Typing, the clipboard and Keys Cafe do not need network access, so you can block it for these apps if you want. These are Samsung's apps, so their own online features are still inside.

## Support my work

These builds are free. If they help you, you can support my work:

- [Buy me a coffee on Ko-fi](https://ko-fi.com/essam474)
- [Donate on Liberapay](https://liberapay.com/essam474)

Thank you!

## Disclaimer

Unofficial. These are modified builds of Samsung apps, signed with a private key, not Samsung's. Not affiliated with or endorsed by Samsung. Use at your own risk.
