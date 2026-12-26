## LongPathFix 2.1.2

**Please update: this version makes sure every rename can be undone.** Earlier versions went on renaming, and reported success, when the undo record could not be saved, for example on a full disk.

### Fixed
- Each rename is recorded before it is made. If the record cannot be saved, the batch stops there and tells you.
- Undo reports every item it could not restore, also when started from the summary window.
- Undo no longer freezes the window, and large batches write much less to disk.

### Changed
- Files and folders inside Windows and Program Files are never renamed. If you scan a whole drive or `ProgramData`, you confirm a warning before anything is renamed.
- Renaming read-only items is off by default. If you used an earlier version, your saved setting is kept: check it under Settings.

### Security
- Updated components with known advisories.

### Files
| File | Purpose |
|---|---|
| `LongPathFix-Setup-2.1.2.exe` | Installer |
| `LongPathFix-2.1.2-win64-portable.zip` | Portable version |
| `SHA256SUMS.txt` | Checksums for the files above |

Verify a download: `Get-FileHash .\LongPathFix-Setup-2.1.2.exe -Algorithm SHA256` and compare with `SHA256SUMS.txt`.

Builds are not code-signed yet, so Windows SmartScreen may warn about an unknown publisher.

Full list of changes: [CHANGELOG.md](https://github.com/md-anamul-hasan/longpathfix/blob/main/CHANGELOG.md).
