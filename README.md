# Vanta Team

Public archive of Vanta Team logo source files and exports.

## Contents
- `logos/` - original logo files and exported images.
- `CHECKSUMS.sha256` - SHA-256 checksums of archived files.
- `CHECKSUMS.sha256.ots` - OpenTimestamps proof.

## Verify file integrity
```bash
sha256sum --check CHECKSUMS.sha256
```

## Verify timestamp
```bash
ots verify CHECKSUMS.sha256.ots
```

If the timestamp is pending, upgrade it later:
```bash
ots upgrade CHECKSUMS.sha256.ots
```

Vanta Team archive.
