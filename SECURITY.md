# Security Policy

## Supported Versions

Only the latest release is supported with security fixes.

| Version | Supported          |
| ------- | ------------------ |
| 0.1.x   | Yes                |
| < 0.1.0 | No                 |

BloodVLC is a small learning/community project in Blood 0.0.28 (pre-alpha).
There is no long-term support branch.

## Reporting a Vulnerability

**Do not open a public issue for a security problem.**

Report it privately using GitHub's private vulnerability reporting for this
repository:

1. Go to https://github.com/sapthesh/BloodVLC/security
2. Click **Report a vulnerability** (under "Private vulnerability reporting")
3. Describe the problem, how to reproduce it, and what you think the impact is

If private reporting is not available, contact a maintainer through GitHub
instead of posting details in public.

Please give the maintainer a reasonable time to fix the issue before
disclosing it publicly. You will be credited in the fix / CHANGELOG unless
you ask not to be.

## What is in scope

- BloodVLC itself: `main.blood`, the CLI, probe/play/playlist handling, and
  the SQLite playlist (`bloodvlc.db`)
- The GitHub Actions workflows in `.github/workflows/` (build and release)
- The release binaries published from those workflows

## What is out of scope

- **Blood itself** (the compiler, stdlib, and packages): report those to
  https://github.com/anomalyco/blood — Blood is pre-alpha, its ownership
  checker has known gaps, and its cryptography/TLS are unaudited.
- **FFmpeg / ffprobe / ffplay**: BloodVLC shells out to them. Report
  FFmpeg problems to the FFmpeg project. Keep FFmpeg updated on your
  machine; BloodVLC does not bundle it.
- Problems that only happen when you play a file you already know is
  malicious, or when you run BloodVLC on a machine with secrets and point
  it at untrusted files. BloodVLC runs the file through FFmpeg, so treat
  untrusted media with the same care you would in any player.

## Known security notes

- BloodVLC does not make network calls, does not phone home, and has no
  telemetry. It only reads the media files you give it and writes the
  playlist database in the current directory.
- Probing and playback run `ffprobe` / `ffplay` as subprocesses with the
  file path you supply. Do not pass untrusted file paths from untrusted
  input without checking them first.
- The playlist database (`bloodvlc.db`) stores file paths, titles, and
  durations in plain SQLite in the current directory. It contains no
  passwords or credentials.
- Release binaries are built by GitHub Actions from a tagged commit and
  published with SHA256 checksums (`SHA256SUMS.txt`). Verify a download
  with `sha256sum -c SHA256SUMS.txt` before running it.
- Blood 0.0.28 is pre-alpha and its APIs can break between releases. Do
  not use BloodVLC in production or for anything where a player exploit
  would matter.
