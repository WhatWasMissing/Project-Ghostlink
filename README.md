[![Total release downloads](https://img.shields.io/github/downloads/WhatWasMissing/Protect-Ghostlink/total?label=Total%20downloads)](https://github.com/WhatWasMissing/Protect-Ghostlink/releases)
[![Latest release downloads](https://img.shields.io/github/downloads/WhatWasMissing/Protect-Ghostlink/latest/total?label=Latest%20release)](https://github.com/WhatWasMissing/Protect-Ghostlink/releases/latest)

Project Ghostlink is a real-time memory (RTM) tool for PS3, via [PS3MAPI](https://github.com/aldostools/webMAN-MOD).

## Android app (beta)

Ghostlink now also has an Android app. It connects to the PS3 over your local network using webMAN PS3MAPI. The main cheats work, but the Android app is still in beta, so some features may be incomplete or may not work as expected yet.

The Releases page includes separate ARM32 (`armeabi-v7a`) and ARM64 (`arm64-v8a`) APKs. Choose the build that matches your device; for example the Galaxy A20e uses ARM32 and the Galaxy S22 uses ARM64. The phone and PS3 must be on the same local network, and PS3MAPI must be enabled in webMAN MOD. 


## Requirements

- Grab the latest build from the [Releases](../../releases) page.
- A PS3 running **[webMAN MOD](https://github.com/aldostools/webMAN-MOD)** (CFW or HEN).
- **PS3MAPI** enabled in webMAN MOD's settings.

## Enabling PS3MAPI

1. Install [webMAN MOD](https://github.com/aldostools/webMAN-MOD) on your PS3 running CFW or HEN, if needed.
2. From the XMB, go to webMAN's settings.
3. Enable **PS3MAPI**.
4. Note your PS3's IP address. You'll enter it into the app.

## Blackrock and hellomike05

Project Ghostlink is built from a heavily modified version of the [Blackrock PS3 source](blackrock-builds/2026-10-26/README.md). **hellomike05 created Blackrock and deserves explicit credit for the code that formed the base of Ghostlink.** Ghostlink wouldn't exist without his work.

Some features still need more testing or mapping and are marked in the app. If you encounter a problem, please open an issue.

## Help and questions

If you need help with Ghostlink or have a question, message me on Discord at `notarabian` or in-game at `high-scent05`.

## Disclaimer

This tool directly reads and writes PS3 process memory. Use at your own risk. I am almost certain that Destiny legacy will never ban you, but the chance is non zero. If you do not understand how to protect yourself when playing on a modded console invest some time into learning what you're doing.

AI Disclaimer: AI was used in the creation of this project.

## Credits

- **WhatWasMissing** (in-game name `high-scent05`)
- **hellomike05** — Blackrock creator and author of the source Ghostlink was built from
- **[KiPOD](https://github.com/kipod8)** — features used in Ghostlink
- **[Soul](https://github.com/PappaSoul)** — major help with feature implementation

## Known issues

See the [GitHub Issues page](../../issues) for known issues.
