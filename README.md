![BloodVLC — VLC-inspired media player](assets/header.webp)

# BloodVLC

<a href="https://hits.sh/github.com/sapthesh/BloodVLC/"><img alt="Hits" src="https://hits.sh/github.com/sapthesh/BloodVLC.svg?view=today-total&color=fe7d37"/></a>

A VLC-inspired media player CLI written in Blood, built by sapthesh.

## Read this first: what this is not

- This is **not VLC**. It does not decode video in pure Blood, and it is not a
  rewrite of VLC (VLC is roughly a million lines of C/C++ plus FFmpeg).
- Probing and playback shell out to **FFmpeg**: `ffprobe` for metadata,
  `ffplay` for playback. FFmpeg must be installed and on `PATH`.
  If it is missing, `bloodvlc` prints a clear error and does not fake data.
- There is **no GUI** in v0.1.0. This is a CLI. A native Blood UI
  (`pkg/ui`, including `ui.android`) is a future milestone, not this release.
- **Windows is experimental.** Blood on Windows needs Clang plus the MSVC
  build tools. The release workflow attempts a Windows cross-build from
  Linux, which the Blood toolchain does not support here, so the Windows
  asset may be absent; a native Windows build is a follow-up. It has not
  been tested on a real Windows machine here.
- **Android is a cross-compiled binary only, with no APK and no UI.** The
  release workflow produces an `aarch64-linux-android` binary that can be
  run from a shell (Termux / `adb shell`). It is not an Android app.
- **Blood is pre-alpha 0.0.28.** Its APIs can break between releases, and
  its cryptography/TLS are unaudited. Treat this as a learning/community
  project, not production software.

## What it does

- `bloodvlc --version` — prints the version.
- `bloodvlc probe <file> [--json]` — runs `ffprobe`, parses its JSON, and
  prints duration, container format, and video/audio streams
  (codec, width/height, sample rate, channels). `--json` prints the raw
  ffprobe JSON.
- `bloodvlc info <file>` — one-line summary of `probe`.
- `bloodvlc wav <file>` — reads a PCM WAV header in pure
  Blood (no ffprobe): channels, sample rate, bits, duration, walking
  past extra chunks (ffmpeg writes a LIST chunk) to find the data chunk.
- `bloodvlc play <file> [--no-play]` — probes the file, then plays it with
  `ffplay -autoexit` (inherited stdio). `--no-play` prints the ffplay
  command instead of running it. Playback needs a display and an audio
  device; on a headless server ffplay decides the outcome (here it exited
  0 with a dummy video driver and no audio), and `bloodvlc` reports
  ffplay's exit status rather than pretending anything.
- `bloodvlc playlist add <file>` — stores path, title, duration and added
  date (epoch seconds) in SQLite (`bloodvlc.db` in the current directory,
  created on first run).
- `bloodvlc playlist list` — lists the playlist.
- `bloodvlc playlist play <n>` — plays playlist item number `n`.

## Quickstart

```sh
# install Blood 0.0.28 (pinned; see package.blood toolchain)
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# FFmpeg is required at runtime (Debian/Ubuntu)
sudo apt install ffmpeg

blood check
blood lint
blood test
blood build --release -o bloodvlc

./bloodvlc --version
./bloodvlc probe test.mp4
./bloodvlc play test.mp4 --no-play
./bloodvlc playlist add test.mp4
./bloodvlc playlist list
```

## How it is built

- Language: Blood 0.0.28 (pinned in `package.blood`, `toolchain: "0.0.28"`).
- One file: `main.blood`, namespace `bloodvlc`, entry `bloodvlc.main`.
- FFmpeg backend: `std.sys.Process.run` with `std.sys.command` +
  `std.sys.arg` (captured stdout/stderr). ffplay runs with inherited
  stdout/stderr so its window and controls work.
- ffprobe JSON: `std.json.decode` into typed structs (`ProbeDoc`,
  `ProbeStream`, `ProbeFormat`).
- Playlist: `sql` + `sql.sqlite`, same pattern as Shorty
  (`sql"..."` macros, `sql.sqlite.Open("bloodvlc.db", .{})`).
- WAV: pure-Blood little-endian header parsing (`wav_parse`).
- Names: a few types and functions carry the author's handle —
  `SaptheshvPlayer`, `SaptheshvPlaylistItem`, `saptheshv_probe`,
  `saptheshv_play`, `saptheshv_playlist_add/list/play`,
  `saptheshv_version`. Everything else uses plain Blood naming.

## Tests

`blood test` runs 8 tests: version string, ffprobe JSON parsing (with a
realistic fixture including extra fields ffprobe emits), bad-JSON rejection,
argument routing (including `--json`, `--no-play`, bad numbers, unknown
commands), basename handling, the `SaptheshvPlayer` label, WAV header
parsing, and a playlist round-trip in in-memory SQLite.

## Releases

See [RELEASE.md](RELEASE.md) for how to cut a release, what each asset is,
and the platform notes (Linux x86_64 / arm64, Windows x64 experimental,
Android arm64 binary-only).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
