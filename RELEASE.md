# Cutting a release

## How to release

```sh
# 1. Bump the version in package.blood and add a CHANGELOG.md entry.
# 2. Commit, then tag and push:
git tag v0.1.0
git push --tags
```

Pushing a `v*` tag runs `.github/workflows/release.yml`, which:

1. Checks out the tag and installs Blood **0.0.28 pinned** (never `latest`).
2. Runs `blood check`, `blood lint`, `blood test`.
3. Builds the release binaries (see below).
4. Generates SHA256 checksums for every binary.
5. Creates a GitHub Release named after the tag, using GitHub's
   auto-generated release notes (commits since the previous tag) plus the
   CHANGELOG.md entry for that version, and uploads the binaries as
   release assets.

The version in the release comes from the **git tag** (`v0.1.0`).
The version string printed by `bloodvlc --version` comes from
`package.blood` — keep the two in sync when you bump a version, or the
binary will report the old version.

The CHANGELOG.md update step in the workflow only verifies that
CHANGELOG.md contains a section for the tagged version; it does not invent
changelog entries. Write the entry yourself before tagging.

## Release assets

| Asset | What it is | Status |
| --- | --- | --- |
| `bloodvlc-0.1.0-linux-x86_64` | Linux x86_64 release binary | Built and tested here |
| `bloodvlc-0.1.0-linux-arm64` | Linux arm64 release binary (cross-compiled with the `gcc-aarch64-linux-gnu` sysroot) | Cross-built here and verified as an ARM aarch64 ELF (4.8 MB); not run here, no arm64 machine available |
| `bloodvlc-0.1.0-windows-x86_64.exe` | Windows x64 binary | Experimental cross-build from Linux, which the Blood toolchain does not support here — the asset may be absent from a release. Not run on real Windows here; Blood on Windows needs Clang + MSVC build tools |
| `bloodvlc-0.1.0-android-arm64` | Android arm64 cross-compiled binary (NDK, API 28+) | Binary only — **no APK, no UI**. Run from a shell (Termux / `adb shell`). Not run here; needs the NDK sysroot, so the asset may be absent from a release |
| `SHA256SUMS.txt` | SHA256 checksums for all of the above | Generated in CI |

Windows `VERSIONINFO` (product name, description, company, copyright)
comes from the `windows:` block in `package.blood`, which uses the package
name and version.

## Verifying a download

```sh
sha256sum -c SHA256SUMS.txt
./bloodvlc-0.1.0-linux-x86_64 --version
```
