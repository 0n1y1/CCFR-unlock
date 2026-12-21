# Caravan Carnage Fruity Road

This repository contains a sanitized Windows build snapshot of Caravan Carnage Fruity Road.

The build is under `CCFR`. Steam emulator settings, local account identifiers, original backup files, and redistributable installers are excluded from version control.

## Running the build

On Windows, launch `CCFR/Caravan Carnage Fruity Road.exe`.

This repository stores a compiled build. It does not contain the original Unity project source.

## Integrity

`SHA256SUMS.txt` contains SHA-256 checksums for every tracked file under `CCFR`. Verify a downloaded file with PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\CCFR\Caravan Carnage Fruity Road.exe"
```

A matching SHA-256 confirms that the downloaded bytes match this snapshot. Malware analysis requires an antivirus scan and source review.
