# Changelog

All notable changes to BloodVLC are recorded here. The format follows
Keep a Changelog, and the versioning follows SemVer.

## [0.1.0] - 2026-12-31

### Added

- First release: a VLC-inspired media player CLI in Blood 0.0.28.
- `bloodvlc --version` / `version` — prints `bloodvlc 0.1.0 (Blood 0.0.28) - built by sapthesh`.
- `bloodvlc probe <file> [--json]` — ffprobe-backed probing: duration,
  container format, video/audio streams (codec, width/height, sample rate,
  channels). `--json` prints the raw ffprobe JSON.
- `bloodvlc info <file>` — one-line probe summary.
- `bloodvlc wav <file>` — pure-Blood parsing of a standard 44-byte PCM WAV
  header: channels, sample rate, bits, duration. No ffprobe needed.
- `bloodvlc play <file> [--no-play]` — probes the file, then plays it with
  `ffplay -autoexit` (inherited stdio). `--no-play` prints the ffplay
  command instead of running it.
- `bloodvlc playlist add|list|play` — SQLite-backed playlist
  (`bloodvlc.db`): path, title, duration, added date (epoch seconds).
- GitHub Actions: `build.yml` (check/lint/test/release build on push and PR)
  and `release.yml` (tagged releases with Linux x86_64, Linux arm64,
  Windows x64, and Android arm64 binaries plus SHA256 checksums).
- 8 `blood test` tests covering probe JSON parsing, routing, playlist
  round-trip, WAV parsing, and the version string.

### Known limitations

- Not VLC: no pure-Blood video decoding; probing and playback need FFmpeg
  (`ffprobe`/`ffplay`) installed.
- CLI only, no GUI. Windows is experimental. Android is a cross-compiled
  binary only — no APK, no UI.
- `bloodvlc.db` is created in the current directory on first run.
- Blood is pre-alpha 0.0.28; APIs may break in later releases.
