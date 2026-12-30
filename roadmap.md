# syncU3DS roadmap

This roadmap defines the implementation order for syncU3DS. Work is organized around prerequisites, deliverables, and acceptance criteria rather than calendar targets. A milestone is complete only when its acceptance criteria are met.

> **Current project state:** the repository contains experimental Wii U GBA `STATRAM0` application source, a 3DS Checkpoint GBA script, and host-side conversion and save-history tools. The host-side suite is expected to cover the current reference implementation, but the console applications are not yet integrated with the shared version store. No complete hardware-qualified release is claimed.

## Roadmap principles

- Build shared data structures and safety mechanisms before adding more save formats or transports.
- Keep each platform's native save representation alongside its canonical representation.
- Treat every game, region, emulator, and loader combination as potentially distinct until proven compatible.
- Prefer read-only inspection before implementing restore support for a new format.
- Keep experimental adapters from being presented as supported features.
- Do not implement automatic restore until save lifecycle and conflict handling are reliable.
- A milestone may be split into smaller changes, but its acceptance criteria must remain intact.

## Dependency map

```text
M0 — Build and hardware baseline
  └── M1 — Shared bundle, dual-format storage, and history
       ├── M2 — Native 3DS application foundation
       │    └── M3 — Direct 3DS GBA Virtual Console backend
       │         ├── M4 — Direct wireless LAN pairing
       │         ├── M5 — GB and GBC adapters
       │         ├── M6 — NES and SNES adapters
       │         ├── M7 — N64 adapters
       │         └── M11 — DS Virtual Console and installed DS-title adapters
       ├── M8 — WebDAV and self-hosted server sync  <── M4
       │    └── M9 — Google Drive provider
       ├── M10 — Aroma automatic-sync plugin  <── M1, M4, M8, safe save lifecycle
       └── M12 — 3DS and 3Dii U Builder title profiles

M13 — End-to-end qualification
  └── Depends on every milestone included in the release.
```

The format adapters in M5, M6, and M7 can be developed independently after the shared profile contract and platform save services are stable. DS and 3Dii U Builder work is also title-specific and must not block unrelated Virtual Console adapters. Remote providers build on the same bundle and conflict model; they must not introduce a second save-history system.

---

## Milestones

### M0 — Build and hardware baseline

**Purpose:** establish a reproducible starting point and verify the existing GBA transfer path before expanding it.

**Work**
- Build the Wii U application with a documented devkitPro/WUT setup.
- Confirm that the Checkpoint script builds or loads with the intended Checkpoint environment.
- Run a controlled GBA Virtual Console export/import cycle on both consoles using disposable test saves.
- Record actual save paths, title IDs, regions, sizes, and restore behavior for a matched GBA title.
- Add a repeatable hardware test checklist and document the host-side test command.
- Confirm that the source backup remains unchanged by export and staging operations.

**Depends on:** existing source code, working devkitPro/WUT and Checkpoint environments, and access to both consoles.

**Complete when:** the Wii U application builds reproducibly, the Checkpoint script runs, and a real matched GBA save completes a safe round trip without modifying the original backup. Any unresolved platform behavior must be documented as a blocker rather than assumed.

### M1 — Shared bundle, dual-format storage, and immutable history

**Purpose:** create the common save representation that every app, adapter, and transport will use.

**Work**
- Define a versioned bundle manifest containing platform, title ID, region, system, profile ID, source and target format IDs, device identity, file sizes, hashes, and parent-version metadata.
- Require `native.bin` and `canonical.sav` as a pair in each committed version.
- Port the host-side `save_store.py` rules into console-facing libraries, or implement a compatible portable C/C++ library.
- Add immutable history, explicit restore-by-version, integrity checks, and conflict branches.
- Add schema versioning and migration rules so future changes do not strand existing bundles.
- Define how a save that has only one valid representation is marked incomplete and prevented from being restored to an incompatible destination.

**Depends on:** M0 build and hardware baseline.

**Complete when:** host and console-side tests can create, list, verify, restore, and retain multiple versions. Every committed version contains both representations. Versions cannot be edited in place, corrupted bundles are rejected, and conflicts retain both branches.

### M2 — Native 3DS application foundation

**Purpose:** replace the Checkpoint-only user interface with a native 3DS application and establish a reusable save-access layer.

**Work**
- Create a native 3DS application target with title listing, system filters, settings, status, and history screens.
- Add separate save-service interfaces for ordinary 3DS title archives, GBA Virtual Console, DS cartridges, and DSiWare. Do not assume these use the same storage API.
- Add profile selection and a safe read-only inspection mode before enabling write support.
- Implement SD bundle browsing, hashing, version display, and manual import/export UI.
- Use the same bundle manifest, compatibility rules, and profile semantics as the Wii U application.
- Keep the Checkpoint script available as a fallback until native GBA access is qualified.

**Depends on:** M1 bundle and profile contract, plus research into the relevant 3DS save services.

**Complete when:** the native 3DS application launches on hardware, lists title metadata, validates bundle hashes, browses history, and reads/writes only its own test workspace. It must not modify an active title save during this milestone.

### M3 — Direct GBA Virtual Console support on 3DS

**Purpose:** remove the Checkpoint conversion step by implementing GBA Virtual Console save handling directly.

**Work**
- Research and implement the AGB_FIRM GBA Virtual Console save-container read/write path.
- Implement required validation, signing, and commit behavior rather than relying on Checkpoint to convert the save.
- Convert between the native 3DS representation and the canonical GBA save payload while preserving both formats in version history.
- Add round-trip, wrong-title, corrupt-container, interrupted-write, and restore-rollback tests.
- Keep the Checkpoint workflow documented as a fallback until native import and export pass hardware qualification.

**Depends on:** M2 native application and a verified understanding of AGB_FIRM save-container behavior.

**Complete when:** the native application exports and restores a matched GBA Virtual Console save on real hardware, preserves the original version, and remains recoverable after interruption or application restart. Do not remove the Checkpoint fallback until the native path is repeatedly verified.

### M4 — Direct wireless LAN pairing and transfer

**Purpose:** transfer save bundles directly between the Wii U and 3DS without moving the SD card.

**Work**
- Implement a direct local-network session between Wii U and 3DS.
- Add short-lived pairing codes, explicit user confirmation, authenticated sessions, and a bounded transfer protocol.
- Exchange manifests before payloads and validate title identity, format profile, and compatibility before accepting data.
- Verify hashes after transfer and support safe restart or resumption after interruption.
- Add progress reporting, cancellation, timeouts, and actionable error messages.
- Ensure the source save and source bundle remain untouched if pairing, transfer, or validation fails.

**Depends on:** M1 bundle format and conflict model, M2/M3 console-side storage interfaces, and a stable platform networking implementation.

**Complete when:** both consoles pair on the same LAN, exchange a supported GBA test bundle, reject altered or mismatched data, and retain the source save after cancellation or failure.

### M5 — Game Boy and Game Boy Color adapters

**Purpose:** support compatible GB and GBC Virtual Console saves using explicit title and format profiles.

**Work**
- Identify save archive paths and payload layouts for target GB and GBC Virtual Console title families.
- Implement extraction and injection adapters with explicit format and size profiles.
- Validate canonical raw battery-backed save payloads against real samples.
- Preserve the original native representation and any metadata required by the console emulator.
- Start with a small title matrix and add profiles only after both directions are proven.

**Depends on:** M1 profile and version model, M2 platform save services, and representative title samples.

**Complete when:** representative GB and GBC titles pass export, import, integrity, backup-preservation, and in-game boot/save/reboot tests on the relevant consoles. Unsupported profiles must be rejected clearly.

### M6 — NES and SNES adapters

**Purpose:** replace research-only wrapper assumptions with verified NES and SNES title adapters.

**Work**
- Validate VES wrapper structures against real title backups instead of relying only on synthetic fixtures.
- Identify headers, payload boundaries, trailers, emulator metadata, and title-specific fields required for restore.
- Implement NES and SNES extraction/injection independently; do not assume the systems share one wrapper format.
- Record game preset IDs or title-specific metadata where required.
- Preserve unknown wrapper bytes whenever a format permits safe preservation.
- Add real-sample regression tests that verify both the canonical payload and the reconstructed native file.

**Depends on:** M1–M3 and representative Wii U/3DS title backups.

**Complete when:** representative titles from each system pass bidirectional export/import tests on hardware. A profile remains read-only until its injection path is verified. Synthetic VES tests alone do not qualify a title for restore.

### M7 — Nintendo 64 adapters

**Purpose:** support N64 saves without guessing the game's save-chip type or byte order.

**Work**
- Add explicit profiles for EEPROM 4 Kbit, EEPROM 16 Kbit, SRAM, FlashRAM, and Controller Pak where applicable.
- Implement byte-order and container conversion only when the source and destination profiles are known.
- Define per-game payload size, padding, and metadata rules; never infer the save-chip type from file length alone.
- Add title and region profiles while preserving source-native containers.
- Test profiles against representative games and identify any emulator-specific differences.

**Depends on:** M1 manifest/profile system and M2/M3 platform save services, plus verified title samples.

**Complete when:** every supported N64 title has a verified save-chip and byte-order profile and passes extraction, injection, and on-console boot/save/reboot tests. Unknown titles must fail closed rather than receive a guessed conversion.

### M8 — WebDAV and self-hosted server sync

**Purpose:** provide remote sync through user-controlled storage without requiring a commercial cloud account.

**Work**
- Implement a WebDAV provider compatible with self-hosted services such as Nextcloud, ownCloud, or a NAS.
- Add remote bundle listing, upload, download, integrity verification, and retry behavior.
- Store credentials using platform-appropriate protected storage where available; never put passwords or tokens in manifests or logs.
- Reuse the existing bundle identity, version history, and conflict-resolution rules.
- Keep direct LAN transfer and removable-storage transfer available when no server is configured.

**Depends on:** M1 bundle/history model, M4 transfer and transport abstractions, and working network support on both consoles.

**Complete when:** Wii U and 3DS can sync against the same WebDAV library, recover from interrupted transfers, detect stale versions, and preserve both sides of a conflict.

### M9 — Google Drive provider

**Purpose:** add Google Drive as an optional remote storage provider.

**Work**
- Implement a supported Google authorization flow with appropriately scoped access.
- Define token refresh, revocation, protected storage, and account-disconnect behavior.
- Map the shared bundle/version protocol to Drive files and metadata.
- Test authorization failure, account replacement, network loss, and unavailable-service cases.
- Do not make a third-party free storage quota a project dependency.

**Depends on:** M4 shared sync protocol, M8 provider abstraction, and verified TLS/HTTPS and authorization support on the consoles.

**Complete when:** both consoles can connect to the same Drive account and exchange verified bundles without exposing long-lived credentials. If direct OAuth/TLS support is unreliable on Wii U, keep WebDAV/self-hosted sync as the supported remote option and consider a user-operated relay separately.

### M10 — Aroma automatic-sync plugin

**Purpose:** sync supported Wii U saves automatically without racing a game that is still using its save data.

**Work**
- Build a WUPS plugin skeleton and verify title lifecycle events on the supported Aroma/WUPS environment.
- Track supported title launch and exit events without expensive per-frame filesystem polling.
- Establish a reliable indication that a title's save is no longer mounted or being written before taking a snapshot.
- Queue uploads after clean exits without blocking game launch or shutdown.
- Stage a remote update on launch only when automatic restore is enabled for that title and the incoming version is unambiguous.
- Add per-title opt-out, global pause, manual sync, logs, and conflict notifications.
- Define safe behavior for crashes, forced shutdowns, and incomplete writes.

**Depends on:** M1 immutable store, M4 reliable sync transport, M8 provider abstraction, WUPS lifecycle research, and qualified save adapters for the titles being automated.

**Complete when:** tests prove that the plugin never reads or writes a save while its title may be active, handles unclean exits safely, respects opt-outs, and never auto-restores a conflict. If save closure cannot be established reliably, that title remains manual-sync only.

### M11 — Wii U DS Virtual Console and compatible DS titles

**Purpose:** support DS save movement between Wii U DS Virtual Console and compatible installed DS titles or 3DS DS environments.

**Work**
- Research Wii U DS Virtual Console save storage and each target installed DS-title save path separately.
- Distinguish DS cartridge save-chip formats, DSiWare, and forwarder/loader-specific storage; do not treat them as one adapter.
- Define per-title profiles for title IDs, region, save-chip type, archive paths, and metadata translation.
- Implement one end-to-end title adapter before expanding the compatibility list.
- Preserve independent source and destination versions and test both transfer directions.

**Depends on:** M1–M3 save-service architecture, title-specific DS save samples, and reproducible test titles on the relevant systems.

**Complete when:** at least one explicitly identified DS title passes a bidirectional hardware round trip with correct in-game progress and preserved backups. This does not imply universal DS, DSiWare, forwarder, or loader support.

### M12 — 3DS games and 3Dii U Builder ports

**Purpose:** connect ordinary 3DS game saves to compatible Wii U 3Dii U Builder ports through explicit per-title mappings.

**Work**
- Use NSMB2 as an initial candidate, but record the exact source title ID, region, Builder version, output mode, and generated Wii U title ID from the tested build.
- Determine whether the Builder output uses WUP NAND/USB save storage or Aroma SD-backed save mapping.
- Compare source and target save structures and implement a title-specific mapping or translation layer.
- Keep source and target saves as separate history branches until both transfer directions are proven.
- Document each profile and test procedure so additional titles can be added without changing the core sync engine.
- Reject unrecognized Builder builds or mismatched title profiles instead of applying a guessed mapping.

**Depends on:** M1 version/profile model, M2 native 3DS save access, and an installed, reproducible 3Dii U Builder target.

**Complete when:** the initial title passes a bidirectional save test on real hardware with the exact source and target build profiles recorded. Each additional game requires its own compatibility evidence; support for one Builder title must not be advertised as support for all Builder outputs.

### M13 — End-to-end qualification and public beta

**Purpose:** publish only the workflows that have demonstrated safe, repeatable behavior.

**Work**
- Run a compatibility matrix across every title profile marked supported.
- Test interrupted writes, low storage, corrupt bundles, hash mismatches, divergent saves, stale devices, network loss, and restore rollback.
- Verify that both native and canonical representations remain present for every committed version.
- Test clean installs and upgrades across the supported Aroma, Checkpoint, and native 3DS environments.
- Prepare release packaging, known-issues documentation, user guides, license information, and contribution guidance.
- Mark any adapter that has not passed its acceptance criteria as experimental or unsupported.

**Depends on:** only the milestones included in the release. Unqualified adapters must be excluded from the supported feature list.

**Complete when:** the release has reproducible builds, hardware test reports, passing host tests, documented restore and recovery procedures, and no known data-loss path in its advertised workflows.

---

## Cross-cutting requirements

### Dual-format storage

Every committed save version must contain both representations:

- `native.bin`: the exact native file or archive required to restore the save to its source platform.
- `canonical.sav`: the portable payload or canonical archive used for conversion between supported platforms.

The host-side reference store already implements this pair. Integrating it into the Wii U application, native 3DS application, and Aroma plugin is part of M1, M2, and M10. A version is immutable; a changed save creates a new version. If a format cannot produce a valid canonical representation, it must be marked incomplete and must not be used for cross-platform restore.

### Save history and conflict handling

History must never silently use last-write-wins. If one device has advanced and the other has not, the older device may fast-forward after compatibility checks. If both have changed independently, retain both branches and ask the user to choose. Previous versions must not be automatically deleted. Any future retention controls must be explicit and must never remove the only known-good copy.

### Transport and cloud providers

Removable storage and direct LAN transfer must remain usable without a cloud account. WebDAV is the first remote provider because it supports user-controlled servers and NAS devices. Google Drive is an optional provider with separate authorization and transport requirements. No unofficial or third-party free-storage quota should be a hard dependency.

### Per-title compatibility

N64 save-chip type, NES/SNES wrapper metadata, DS save layout, and 3Dii U Builder output identity can vary by title. syncU3DS must reject unknown or unqualified combinations rather than guess. A title profile should identify the exact game, region, platform, save format, relevant emulator or loader, and tested conversion behavior.

## Risks and responses

| Risk | Required response |
| --- | --- |
| No access to both consoles or representative save samples | Keep the affected adapter in research or read-only status until real samples and hardware validation are available. |
| AGB_FIRM signing or container behavior differs from current assumptions | Retain Checkpoint as a fallback; do not bypass platform validation or attempt an unverified restore. |
| Wii U TLS or OAuth support is unreliable | Keep WebDAV/self-hosted sync as the remote option and evaluate a user-operated relay separately. |
| Aroma cannot reliably detect that a save is no longer in use | Keep automatic sync disabled for that title; do not infer save closure from a timer. |
| Save formats vary across games, regions, emulators, or loaders | Require explicit profiles and title-specific tests; do not generalize from a single successful game. |
| A new title is requested | Add a profile and qualification plan for that title without weakening the shared compatibility checks. |

## Release policy

A format or title is **supported** only after its adapter passes automated tests and a real-console export/import/boot/save/reboot test in every direction the project claims to support. Source code, synthetic fixtures, and matching file sizes are not sufficient. Every release must clearly label experimental paths, preserve independent backups, and document how to recover a previous version.
