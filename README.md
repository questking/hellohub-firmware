# Hello Hub firmware releases

Signed firmware images for Hello Hub boards (ESP32). Boards download their updates from the
**Releases** of this repository; there is no source code here.

Each release contains

- `hellohub-<version>.signed.bin` – the firmware image followed by an ECDSA P-256 signature
- `manifest.json` – version, size, SHA-256 and download address, itself signed

A board installs a file only if both signatures verify against the public keys compiled into its
firmware, the version is newer than the one it runs, and nothing it controls is running at that
moment. A new firmware that does not start properly is rolled back automatically.

Updating a board: open its web page → **Hub → Firmware** (check / install / automatic), or use the
Hello app. A board that has never run firmware 2.1 or later needs one update over USB first.
