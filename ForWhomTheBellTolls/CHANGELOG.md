# Changelog

## 1.0.0

- Initial release of **For Whom the Bell Tolls**.
- Plays an embedded death bell sound on local and remote player deaths, routed through Valheim's GUI/SFX mixer.
- Displays cause-of-death messages on the center screen (for your own death), in chat, and in the top-left notification area (for other players' deaths), while suppressing Valheim's overlapping built-in `"YOU DIED!"` message.
- Includes 58 built-in creature-specific death messages and 22 environmental death type messages, with per-client config and optional `creature_messages.txt` overrides in `BepInEx/config/`.
- Adds a **Death Bell** volume slider to **Settings → Audio** with Back-button revert support.
