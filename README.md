# Dhwani — releases

**Dhwani** is a pro audio capture app for macOS by [NavTakniq](https://navtakniq.com).
Capture audio from any running app — Spotify, Chrome, Zoom, anything —
to high-quality WAV / FLAC / M4A files, with per-source EQ, compressor,
peak limiter, BS.1770 LUFS metering, scheduling, microphone mixing, and
a global hotkey.

This repo hosts download builds. The source code is private.

## Download

Latest build: **[github.com/gausin3/dhwani-releases/releases/latest](https://github.com/gausin3/dhwani-releases/releases/latest)**

Each release contains a single zip (`Dhwani-X.Y.Z.zip`) with:

- `Dhwani.app` — the application
- `INSTALL.md` — install instructions (Gatekeeper bypass, first-launch tips)
- `EULA.txt` — license terms
- `ATTRIBUTION.txt` — open-source attribution

## Requirements

- macOS 14 (Sonoma) or later
- Microphone permission (Apple gates app-audio capture through this — Dhwani never records the mic unless you explicitly enable it)
- Apple Silicon or Intel — the binary is universal

## Status

**Alpha.** Currently distributed to friends and early testers under a
restricted license — please don't redistribute. A public Mac App Store
launch and a notarized Direct download channel are planned once the
Apple Developer account paperwork clears.

## License

Dhwani is **proprietary software, distributed only via this repo**. See
`EULA.txt` inside any release zip for the full terms. Quick summary:

- ✅ Install on Macs you own
- ✅ Make backups for personal use
- ❌ Redistribute the zip to others
- ❌ Reverse-engineer the binary

The application is built on top of [AudioCap](https://github.com/insidegui/AudioCap)
by Guilherme Rambo (BSD 2-Clause). That license is preserved in
`ATTRIBUTION.txt` inside every release.

## Reporting bugs

Email or DM with:

1. What you were doing
2. What you expected
3. What actually happened
4. Console logs from `log stream --predicate 'process == "Dhwani"' --level debug --style compact`

## Updates

Watch this repo, or check the releases page periodically. Each release
has a SHA-256 checksum in the release notes so you can verify integrity
after download:

```bash
shasum -a 256 ~/Downloads/Dhwani-X.Y.Z.zip
```
