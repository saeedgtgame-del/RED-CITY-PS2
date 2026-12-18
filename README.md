# RED CITY — PlayStation 2

A homebrew PlayStation 2 game project targeting OPL/USB.

## Build outputs

The GitHub Actions workflow builds:
- `RED_CITY_GAME.ELF` — game executable
- `RED_CITY_RENDER_TEST.ELF` — diagnostic render executable
- `RED_CITY.iso` — ISO9660 disc image containing `SYSTEM.CNF` and `RED_CITY.ELF`

## Run with OPL

Use the generated ISO with OPL or install it to a compatible USB device using the normal OPL game-installation workflow. Compatibility must still be verified on real PS2 hardware.

## Current prototype

The codebase contains an early low-poly 3D city scene, player movement, one drivable vehicle, traffic/NPC entities, a time-of-day cycle, weather effects, HUD/map/phone prototypes, and a five-stage opening mission path.

## Planned gameplay work

The prototype still needs a larger connected explorable city, functional property/garage ownership and saving, and a complete wanted-level/police pursuit loop. These are not represented as finished features yet.
