# Contributing to BloodVLC

Thanks for wanting to help. BloodVLC is a small, learning/community project:
a VLC-inspired media player CLI in Blood, built by sapthesh. It is not VLC,
and it does not decode video in pure Blood — probing and playback use FFmpeg.

## Quick start

```sh
# Blood 0.0.28 is pinned in package.blood — use that version, not latest.
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# FFmpeg is required at runtime and for the tests (ffprobe / ffplay)
sudo apt install ffmpeg

blood check
blood lint
blood test
blood build --release -o bloodvlc

./bloodvlc --version
./bloodvlc probe test.mp4
```

## What to work on

Good first contributions:

- Bug fixes in `main.blood` (probe parsing, WAV parsing, playlist, error messages)
- More tests in the `blood test` suite
- Documentation fixes in `README.md`, `RELEASE.md`, `CHANGELOG.md`
- Small, honest improvements: better error messages, `--help` output, exit codes

Please do not open a PR that claims a feature BloodVLC does not have — for
example, do not claim pure-Blood H.264/H.265/VP9/AV1 decoding, a GUI, or a
tested Windows/Android build unless you actually built and ran it on that
platform and can say so in the PR.

## Ground rules

- Keep the project small and honest. One file (`main.blood`) is intentional
  for v0.1.x.
- Keep the `saptheshv` / `sapthesh` names where they already exist
  (`SaptheshvPlayer`, `saptheshv_probe`, `saptheshv_play`, and so on).
  Do not rename everything, and do not add "Sapthesh V" with a space.
- No emojis in the README or docs.
- No telemetry, no tracking, no network calls from the player itself.
- Do not add a dependency on a new package without saying why in the PR.
  Blood is pre-alpha 0.0.28 and its APIs break between releases, so pin
  versions and keep `package.lock` in sync (`blood pkg lock --offline`
  works when the network is slow; see AGENTS.md).

## Before you open a PR

Run all of these, and make sure they pass:

```sh
blood check
blood lint
blood test
blood build --release -o bloodvlc
```

Then test the binary by hand on at least one real file:

```sh
./bloodvlc probe <file>
./bloodvlc play <file> --no-play
./bloodvlc playlist add <file>
./bloodvlc playlist list
```

If you changed behaviour, update the docs in the same PR:

- `README.md` — commands, limits, and how it is built
- `CHANGELOG.md` — add an entry under `## [Unreleased]`
- `RELEASE.md` — only if the release process changed

Do not bump the version in `package.blood` in a normal PR. Version bumps
happen when a release is cut: bump `package.blood`, add the CHANGELOG
entry for that version, commit, then tag `vX.Y.Z` (see RELEASE.md).

## Pull requests

- One change per PR. Keep it focused and easy to review.
- Fill in the pull request template. Say what you changed, how you tested
  it, and on which platform (Linux x86_64 / Linux arm64 / Windows /
  Android). If you did not test on Windows or Android, say so — do not
  leave it blank.
- Use the issue templates when you file a bug or a feature request, so the
  report has the version, the command, and the output needed to reproduce it.
- Be kind in review. This project follows the Code of Conduct in
  `CODE_OF_CONDUCT.md`.

## Reporting bugs

Use the bug report template (`.github/ISSUE_TEMPLATE/bug_report.md`) and
include: the BloodVLC version (`bloodvlc --version`), the Blood version,
your OS, the exact command, and the full output. A sample file or a
`ffmpeg` command that creates one helps a lot.

## Security

Do not open a public issue for a security problem. See `SECURITY.md`.
