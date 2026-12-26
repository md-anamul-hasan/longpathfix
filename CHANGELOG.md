# Changelog

All notable changes to LongPathFix are documented in this file. Versioning follows [Semantic Versioning](https://semver.org/); the canonical product version lives in `Cargo.toml`.

## [2.1.2] - 2026-12-27

### Fixed
- **No rename without an undo record.** Each rename is now recorded before it is made. If the record cannot be saved (disk full, file locked), the batch stops and says so; earlier versions went on and reported success. If History cannot be updated after an undo, that is reported too.
- After "Undo Batch Now", items that could not be restored are reported instead of a plain success message.
- Undo runs in the background and no longer freezes the window. Large batches no longer rewrite the whole undo file after every rename.

### Changed
- **Items inside Windows and Program Files are never renamed**, also when a whole drive was scanned. For a whole drive or `ProgramData`, the last dialog repeats the warning and asks for a confirmation.
- "Clear Read-only attribute" is off by default. Settings saved by an earlier version keep their value.

### Security
- Updated `serde_json` (1.0.157), `url` (2.5.9) and `cookie` (0.18.4) to patched releases.

### Build
- Actions are pinned to commits, and publishing runs in its own job, the only one with write access. The release job checks the release notes first and signs through SignPath once that is set up.
- `cargo audit` and `cargo deny` run as separate CI steps, so a failed audit is no longer hidden.

## [2.1.1] - 2026-11-19

### Changed
- New look: Technical Glassmorphism v1.0, the design system of mdanamulhasan.com. Slate canvas, Precision Cobalt accent with PLM teal highlights in dark mode, hairline borders, crisp 6/10/14 px corners, restrained shadows.

## [2.1.0] - 2026-11-19

### Changed
- New look: Technical Glassmorphism v1.0, the design system of mdanamulhasan.com. Slate canvas, Precision Cobalt accent with PLM teal highlights in dark mode, hairline borders, crisp 6/10/14 px corners, restrained shadows.

## [2.0.0] - 2026-11-14

Complete architectural transformation from `.NET 10 / WPF` to a 100% native **Rust + Tauri 2** Windows desktop application with a redesigned Fluent-inspired TypeScript/React interface.

### Added
- Native Win32 engine (`crates/longpathfix-core`) using `windows-sys` (`FindFirstFileExW`, `GetFileAttributesExW`, `MoveFileExW`, `CreateFileW`, `GetVolumeInformationW`) over `\\?\` and `\\?\UNC\` extended paths up to ~32,767 UTF-16 code units.
- Bounded-parallel directory scanner with cancellation, symlink/junction loop protection (`FILE_ATTRIBUTE_REPARSE_POINT`), inaccessible-folder accounting, and live progress updates.
- Dedicated security boundary module enforcing lexical root normalization, single-segment name checks, TOCTOU parent reparse-point checks before every rename/undo, hardened DLL search order (`SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_SYSTEM32)`), and strict Tauri CSP/capabilities.
- Dry-run verification stage classifying every planned rename (`Ready`, `ReadOnly`, `TargetAlreadyExists`, `SourceMissing`, `LockedByProcess`, `InvalidBoundary`) before modifying disk.
- System Diagnostics view reporting `HKLM\...\LongPathsEnabled`, Windows build number, embedded PE `longPathAware` manifest state, mounted volume filesystem capabilities (`NTFS`, `ReFS`, `exFAT`, `FAT32`, case sensitivity, reparse support), and an explicit UAC-elevated `"Enable Windows Long Paths…"` helper (`ShellExecuteExW` `"runas"` `--enable-long-paths`).
- Redesigned UI (`src-ui/`) built with React 19, TypeScript 5.8, and Vite 6 following the documented `DESIGN.md` system: dark/light/system themes, live PathGauge before/after length visualization, Path Inspector drawer, sortable/filterable findings table, Repair Preview diff modal, History batch undo, Settings & Field Guide, keyboard navigation, and WCAG 2.2 AA accessibility attributes.
- Automated `cargo test` suite (40 unit tests + 8 disk integration tests), `cargo-deny` policy (`deny.toml`), CI workflow (`.github/workflows/ci.yml`), portable ZIP packaging, and generated `THIRD_PARTY_NOTICES.md`.

### Changed
- Application metadata and Inno Setup installer updated to `v2.0.0` while preserving `AppId={{25FFAF8A-4D8A-5C88-B27E-FD990DE9FB1B}}` for seamless in-place upgrades over `1.1.0` (automatically cleaning legacy `.NET` DLLs and runtime JSON files).
- History storage (`%APPDATA%\LongPathFix\history\*.json`), `rename-log.csv`, and settings (`settings.json`) remain compatible with `1.x` files so existing undo batches continue to work.
- Logging expanded to rotated JSON-lines logs under `%APPDATA%\LongPathFix\logs\longpathfix.log` plus `error.log`.

### Removed
- All legacy C#, WPF, XAML, `.csproj`, `.slnx`, and `.NET 10` runtime dependencies and build scripts.

## [1.1.0] - 2026-10-22

First open-source release (MIT). Earlier builds were a paid product; this release removed licensing entirely so every feature is free.

### Added
- Finds long paths, over-long names, trailing dots and spaces, reserved names, illegal characters and case clashes.
- Shows the full rename plan before anything changes; limits of 259, 240 or 200 characters.
- Renames safely (only names change), logs every rename and undoes a batch from the History page.
- Exports the findings as CSV.
- Light and dark themes; self-contained installer.

### Removed
- Licence-key activation, the licence dialog, evaluation limits and the licence-server connection.
