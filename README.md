# ASE-DamageNumbers

Floating damage text coloured per viewer - green for damage you caused, red for everyone else's. Split out of DamageAdjuster; carries only the damage text.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `damagenumbers.reload` (console, admin)

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/DamageNumbers/` and run `plugins.load DamageNumbers` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
