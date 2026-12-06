# FEMS documentation

FEMS is a Windows mod manager for False Echo Demo. Source code and downloadable releases are not published in this repository.

## Current build

FEMS 0.0.1 supports Steam App `5072320`, Steam build `26889447`, and game version `0.9.9.7`. FEMS checks the exact SHA-256 hashes of `False Echo.exe` and `data.win`. Steam build IDs are used for discovery, not as the compatibility check.

## Mod packages

A `.femod` is a ZIP package with a `mod.json` manifest and files under `content/`, `assets/`, or `media/`. FEMS validates ZIP paths, package checksums, dependencies, conflicts, load order, and every changed payload before installing it.

FEMS can replace existing content tables, texture pages, sprite frames, shader stages, and sound entries. It cannot add new engine resources, add a compiled executable day slot, patch arbitrary native code, or replace unsupported resource types.

There is no official mod catalogue yet. Mod authors distribute and support their own packages.

## Safety

FEMS does not run code from mods or collect telemetry. The installer verifies the supported game build, stages changes, backs up managed files, and can restore the originals through `FEMS.exe uninstall`.

The F8 panel appears only over a fullscreen game that owns the foreground. It closes itself in windowed mode or when another window becomes active.

## More information

- [Contributing](../CONTRIBUTING.md)
- [Changelog](../CHANGELOG.md)
- [Security](../SECURITY.md)
- [Support](../SUPPORT.md)
