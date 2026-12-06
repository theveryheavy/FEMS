# FEMS - False Echo Modding Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/badge/Release-not%20published-lightgrey)](https://github.com/theveryheavy/FEMS/releases)

[Report a problem](https://github.com/theveryheavy/FEMS/issues) · [View documentation](docs/README.md)

## Overview

FEMS is a Windows mod manager for **False Echo Demo**.

The published package is version **0.0.1**. It runs from one `FEMS.exe`, with no Python runtime or launcher scripts. It can find the supported Steam game, verify its files, install mods, launch the game, and show an F8 mod panel over fullscreen play.

FEMS 0.0.1 has one supported build:

- Steam App: `5072320`
- Steam build: `26889447`
- Game version: `0.9.9.7`
- `False Echo.exe`: SHA-256 `2f98d0974972ddea63e856ad4c2fb9e287839eb52e0c76730859689a3c9323b2`
- `data.win`: SHA-256 `18c7d6e04dd5722fac9adbdc4878149a96a39b8b723a0abb383d8618649b9c34`

This repository does not publish FEMS source code, executables, releases, game files, or extracted game content.

## What it does

- Applies `.femod` packages containing content, texture, sprite, shader, and sound changes.
- Checks package checksums, dependencies, conflicts, and load order.
- Backs up managed game files and can restore the original files.
- Opens an F8 overlay while the game is fullscreen and in the foreground.
- Exposes commands for installing mods, checking the installation, and creating mod packages.

FEMS does not run code from mods. It does not add new GameMaker resources, add executable day slots, patch arbitrary native code, or collect telemetry.

## Availability

FEMS source and release files are not available here. No GitHub Release is published.

## Documentation

- [Documentation](docs/README.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Security](SECURITY.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [AI assistance](AI-ASSISTANCE.md)

## License

FEMS uses the [MIT License](LICENSE). False Echo and all game content remain the property of their respective owners. Don't redistribute game files, extracted assets, or patched game executables.
