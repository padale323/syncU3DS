# syncU3DS

**Cross-console save syncing for Wii U and Nintendo 3DS.**

syncU3DS is an experimental homebrew project focused on moving compatible save data between Wii U and Nintendo 3DS systems. Its long-term goal is to let supported games share progress while preserving each console's native save data and keeping recoverable versions of every change.

> [ℹ️ ACKNOWLODGEMNTS]
> **This project is made with AI and "vibe coded" for myself --- being that it has not been reviewed. Use at your own risk. I uploaded this as a reference if anyone ever wants to make a proper version or for people desperate. I am not accountable for any damage to saves caused by this.

> [!WARNING]
> ** This is also Early development. Not a release-ready save manager.** The repository contains experimental GBA Virtual Console workflows and host-side save-format tools. The console applications are not yet fully integrated with the shared save-history system, and the supported workflows have not completed end-to-end hardware qualification. Keep independent backups of your saves. Test with disposable saves before attempting any restore.

## Project status

| Component or feature | Status |
| --- | --- |
| Wii U GBA Virtual Console | Experimental Aroma application source for staging `STATRAM0` data from SaveMii backups. |
| 3DS GBA Virtual Console | Checkpoint script source using Checkpoint's raw `.sav` backup and restore workflow. |
| Dual-format save storage | Host-side reference implementation stores native and canonical representations together. Console integration remains pending. |
| Save history and integrity | Host-side immutable version store with SHA-256 verification and restore support. |
| NES / SNES / N64 | Initial host-side helpers and profiles; not qualified for retail-title restore. |
| GB / GBC | Adapter work planned. |
| Native 3DS application | Planned. `3ds-native/` contains design notes, not a finished application. |
| Wireless and cloud sync | Protocol and provider design planned; no working console sync client yet. |
| Aroma automatic-sync plugin | Requirements documented; no completed WUPS plugin yet. |
| DS and 3Dii U Builder support | Per-title research and adapter work planned. |

See [roadmap.md](roadmap.md) for the dependency-ordered implementation plan and completion criteria.

## Roadmap overview

The project is being developed in dependency order:

1. Stabilize the existing Wii U and 3DS workflows and validate them on real hardware.
2. Integrate the shared save-bundle format, dual-format storage, integrity checks, and version history.
3. Build the native 3DS application and direct GBA Virtual Console support.
4. Add direct local-network pairing and transfer.
5. Add and qualify GB, GBC, NES, SNES, and N64 save adapters.
6. Add remote storage providers, beginning with WebDAV and then evaluating Google Drive.
7. Implement opt-in Aroma automatic syncing with safe save-lifecycle handling.
8. Add per-title DS and 3Dii U Builder compatibility profiles.
9. Run end-to-end compatibility and recovery testing before publishing a supported release.

Some format-adapter work can proceed independently after the shared profile and storage interfaces are stable. A feature is not considered supported just because its code or a synthetic test exists; it must pass the acceptance criteria in [roadmap.md](roadmap.md).

## Design goals

- **Preserve both formats.** Each committed version should retain the platform-native representation and a canonical representation for conversion.
- **Keep save history.** Changes create new versions. Existing versions are not silently overwritten.
- **Detect conflicts.** Divergent saves must be preserved and presented for a user decision instead of silently applying last-write-wins.
- **Validate compatibility.** Match title identity, region, format profile, and required metadata. File size alone is never enough.
- **Support multiple transports.** Start with removable storage, then add direct LAN transfer and optional remote providers.
- **Make automation safe.** Automatic syncing must be opt-in and must not read or write a save while a game may still be using it.
- **Use title-specific profiles.** Where save layouts differ by game, region, emulator, or loader, describe those differences explicitly.

## How syncing is designed to work

1. **Capture:** a platform adapter reads a save or a supported backup. It does not assume every save is an ordinary file.
2. **Normalize:** the adapter creates a canonical payload while retaining the exact native representation needed for recovery on the source platform.
3. **Version:** syncU3DS stores both representations with hashes, title identity, format identifiers, profile information, and parent-version metadata.
4. **Transfer:** a transport moves the verified bundle using removable storage, a local network, or a configured remote provider.
5. **Restore:** the destination checks the title profile and compatibility, stages the incoming data, and preserves a recoverable restore point before applying it.

The host-side reference store implements the dual-file version layout. Integrating that format into the Wii U and 3DS applications is still part of the roadmap.

## Current GBA Virtual Console workflow

The existing console source uses a manual shared-storage workflow:

- **Wii U:** create a SaveMii backup of the GBA Virtual Console title. The Aroma application reads or stages the `STATRAM0` save inside the backup and prepares a transfer file.
- **Nintendo 3DS:** create a GBA Virtual Console backup with Checkpoint 5.x, then run the syncU3DS Checkpoint script to export or import the raw `.sav` data.
- **Apply an imported 3DS save:** use Checkpoint's Restore operation.
- **Apply an imported Wii U save:** restore the staged SaveMii backup using SaveMii.

This workflow is experimental. The 3DS side currently relies on Checkpoint for portable GBA save export and restore handling. Direct GBA Virtual Console support in the native 3DS application is planned so the Checkpoint conversion step can become unnecessary.

## Repository layout

```text
syncU3DS/
├── 3ds/                    Checkpoint GBA transfer script source
├── 3ds-native/             Native 3DS application design notes
├── aroma-plugin/           Aroma automatic-sync plugin requirements
├── docs/
│   ├── 3DIIU_PROFILES.md   Per-title 3Dii U Builder mapping design
│   ├── FORMAT_ADAPTERS.md  Save-format adapter rules and status
│   ├── REFERENCES.md      Research references
│   └── SYNC_AND_HISTORY.md Bundle, history, conflict, and transport design
├── profiles/               Machine-readable format and title profiles
├── tools/
│   ├── save_store.py       Host-side immutable dual-format version store
│   ├── statram.py          GBA STATRAM0 reference converter
│   ├── format_adapters.py  Initial host-side format helpers
│   └── test_*.py           Host-side unit tests
├── wiiu/                   Wii U Aroma application source
├── build-wiiu.sh           Wii U build helper
├── roadmap.md              Full dependency-ordered implementation roadmap
└── README.md               Project overview and setup guide
```

## Requirements

### Host-side tools

- Python 3.9 or newer.
- No third-party Python packages are required for the included reference tools and tests.

### Wii U development and testing

- devkitPro with the Wii U development packages and WUT toolchain.
- A Wii U configured to run Aroma homebrew.
- SaveMii or another compatible way to create and restore Wii U save backups.

### Nintendo 3DS workflow

- A homebrew-enabled Nintendo 3DS family system.
- Checkpoint 5.x for the current GBA Virtual Console script workflow.
- A GBA Virtual Console title with a Checkpoint backup.

The repository does not include compiled console binaries or the console development toolchains.

## Run the host-side tests

From the repository root:

```sh
python3 -m unittest discover -s tools -v
```

The host-side suite covers the `STATRAM0` reference converter, dual-format save history, hash verification, tamper detection, path validation, N64 byte-order helpers, and synthetic VES-wrapper round trips.

> [!IMPORTANT]
> Passing host tests does not prove that a save format works with a retail game. Synthetic NES/SNES wrapper fixtures are not sufficient evidence to enable restore for a real title. See [docs/FORMAT_ADAPTERS.md](docs/FORMAT_ADAPTERS.md).

## Build the Wii U application

Install the Wii U devkitPro packages on the build machine:

```sh
dkp-pacman -Syu --needed wiiu-dev
```

Build from the repository root:

```sh
./build-wiiu.sh
```

Or build directly:

```sh
cd wiiu
make
```

The intended output is `wiiu/syncU3DS.wuhb`. Install it to:

```text
sd:/wiiu/apps/syncU3DS/syncU3DS.wuhb
```

The WUT toolchain is not bundled. A successful local build still requires validation on a real Wii U.

## Install the 3DS Checkpoint script

Copy `3ds/syncU3DS.c` to the Checkpoint universal scripts directory on the 3DS SD card:

```text
sdmc:/3ds/Checkpoint/scripts/universal/syncU3DS.c
```

Open Checkpoint, select a GBA Virtual Console title, open its Scripts menu, and run syncU3DS. Create a Checkpoint backup before running the script. Checkpoint handles the final 3DS GBA save restore operation.

This script is **not** the planned native 3DS application. See [3ds-native/README.md](3ds-native/README.md).

## Save safety and compatibility

- Do not use equal file size as the only compatibility check.
- Do not assume games with the same name, region, or system use the same save layout.
- N64 profiles must identify the save-chip type and byte order.
- NES and SNES wrapper handling must be validated against real title samples before restore is enabled.
- GBA Virtual Console, DS cartridge saves, DSiWare, and ordinary 3DS title saves have different access and storage requirements.
- A 3Dii U Builder port needs an explicit mapping to its source 3DS title and exact Wii U output/save mode.
- Automatic restore must stop if a conflict exists or the application cannot verify that the title's save is no longer in use.
- Keep independent backups outside syncU3DS when testing an adapter or restore path.

For adapter qualification requirements, see [docs/FORMAT_ADAPTERS.md](docs/FORMAT_ADAPTERS.md), [docs/SYNC_AND_HISTORY.md](docs/SYNC_AND_HISTORY.md), and [roadmap.md](roadmap.md).

## Contributing

Contributions are welcome. Useful areas include save-format research, per-title profiles, synthetic test fixtures that do not contain copyrighted game data, host-side tests, console UI work, and hardware validation reports.

Do not submit personal save files, console identifiers, account tokens, or copyrighted game content. For format research, document the hardware, title ID, region, adapter version, file characteristics, and test procedure without publishing private data.

## License

A license has not yet been selected for this repository. Until a `LICENSE` file is added, do not assume that the source is available for redistribution, modification, or commercial use.
