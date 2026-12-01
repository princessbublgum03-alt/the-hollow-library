# OpenRetro Android — project proposal

A native Android multi-system emulator frontend inspired by the usability of RetroArch.
This document is a proposal only; it does not add emulator cores or redistribute copyrighted games.

## Product direction
- Android-first interface for phones, tablets and handheld devices.
- Kotlin UI with a C++ runtime boundary through JNI.
- Modular core registry so emulator implementations can be integrated independently.
- User-supplied game files only; no ROMs, BIOS images, proprietary game assets, or commercial binaries are distributed.

## Proposed modules
- `app/`: Android app shell, navigation and lifecycle.
- `frontend/`: game library, metadata, playlists and artwork.
- `core-api/`: stable core contract and capability model.
- `runtime/`: session lifecycle, input/audio/video bridges.
- `input/`: gamepad mapping, touch controls and profiles.
- `storage/`: save files, states, thumbnails and SAF document access.
- `settings/`: per-core and global options.
- `native/`: JNI and native runtime scaffolding.
- `cores/`: separately licensed core integrations; each core must retain its own license and notices.

## Initial milestone (MVP)
1. Android app shell and library screen.
2. Import game files with Android Storage Access Framework.
3. Core catalog showing installed / unavailable states.
4. Core API contracts and mock runtime for UI development.
5. Controller mapping and configurable touch overlay.
6. Save-data directory model and session metadata.
7. GitHub Actions build workflow and basic tests.

## Core API contract (planned)
Each core adapter should expose:
- stable identifier and display name;
- supported file extensions and platform/system identifier;
- initialization and shutdown;
- load content and unload content;
- video frame delivery;
- audio sample delivery;
- input polling;
- save RAM read/write;
- optional save-state capability;
- structured error reporting.

A mock implementation should be used until a real core is integrated and its license, provenance, Android ABI support and redistribution terms are verified.

## Legal and provenance policy
- Do not copy code or assets from unrelated projects unless their license explicitly permits the intended use.
- The Oblivion_Android repository has a mixed license notice and restricts its release binaries. Do not copy its APKs or proprietary binary improvements.
- OpenDE-Android's repository identifies its Android port as MIT licensed; any future reuse must preserve the copyright and license notices and separately audit its bundled dependencies and upstream sources.
- Never package game ROMs, BIOS files, proprietary game data, or copyrighted artwork.
- Keep a `THIRD_PARTY_NOTICES.md` entry for every imported dependency and core.

## Reference projects
- https://github.com/ttom795/Oblivion_Android
- https://github.com/JMAccorsi/OpenDE-Android

## Status
Planning document. No emulator core is integrated and no APK is produced by this proposal.
