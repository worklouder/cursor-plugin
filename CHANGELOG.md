# Changelog

All notable changes to this plugin. Versions follow [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-12-29

### Features

- **setup:** messages on the setup page appear as toasts that clear after a few seconds.
- **setup:** each preference has an info button that explains what it does.

### Fixes

- **devices:** an error about invalid device information no longer stays on the setup page after the device connects.
- **helper:** a lock file left by a helper that stopped while writing it is replaced instead of blocking the plugin until it is deleted by hand.
- **helper:** replacing an older helper retries when the upgrade is slow, instead of failing at once.
- **helper:** setup opens once on first install, even when several Cursor windows are open.

## [1.2.0] - 2026-12-01

### Features

- **devices:** the device picker, layer prompt and status show the device's name instead of its serial number. If Input doesn't report a name, they show the model or device ID. Devices with the same label are numbered.
- **deps:** updated Input Kit to 0.5.0, which adds device names and allows faster device updates over USB.

## [1.1.0] - 2026-11-24

### Features

- **layer:** the bundled Cursor layer turns its backlight and underglow off instead of copying the lighting of the profile's last layer.
- **layer:** the Cursor action groups use Input's blue (#0D72FF).
- **deps:** updated Input Kit to 0.4.0, which checks layer definitions before sending them.

## [1.0.0] - 2026-11-13

First public release on the Cursor Marketplace.

- Six Agent Keys that open your chats in the Agents Window and show their status with lighting.
- Dial navigation between chats, plus New Chat, Model Picker, Approve, Decline, Send and hold-to-talk controls.
- A guided setup page for pairing with Input and adding the bundled Cursor layer.
- Settings for brightness, dimming, the off timer and how chats are arranged on the keys.
- Support for macOS and Windows using the runtime that ships with Cursor.
