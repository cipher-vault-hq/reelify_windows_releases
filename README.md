# Reelify Windows — Release Engineering Channel

> Artifact-only distribution endpoint. Source trees, build definitions, signing
> material, and CI runners are maintained in a separate private repository. They
> are intentionally not mirrored here.

## 1. Channel scope

This repository publishes release-approved Windows x64 artifacts for Reelify.
It is not a source distribution, SDK, or developer preview channel. Every asset
attached to a release is produced by the release runner from a tagged build and
is treated as immutable after publication.

The release channel follows a linear promotion model:

| Stage | Identifier | Visibility |
| :--- | :--- | :--- |
| Candidate | `vX.Y.Z-rc.N` | Internal |
| Stable | `vX.Y.Z` | Public |
| Hotfix | `vX.Y.Z+hf.N` | Public, only when required |

Only stable tags are marked as `latest`. Candidate tags are never promoted by
retagging; a candidate that passes acceptance is rebuilt and re-tagged.

## 2. Release identifiers

- Tag format: `vMAJOR.MINOR.PATCH` (SemVer 2.0.0).
- Build metadata is not encoded in the tag; it is recorded in the runner log
  and the release checksum block.
- Asset name is stable across versions: `reelify_windows_setup.exe`.
- Release title format: `Reelify Windows x64 vX.Y.Z`.
- Release notes always include the SHA-256 of the published installer.

The stable asset name is deliberate: the website and update endpoints resolve
`releases/latest/download/reelify_windows_setup.exe`, so the download URL does
not change between versions.

## 3. Artifact contract

The published installer is a PE32+ executable targeting Windows x64 (AMD64).
It is produced by the Windows release runner with:

- Flutter release AOT snapshot for the Dart entrypoint.
- MSVC x64 release runtime, statically linked where required.
- CMake/Ninja native helpers built with the pinned toolchain.
- Inno Setup packaging with per-user installation defaults.
- Bundled runtime dependencies resolved from the lockfile, not from the host.

The installer must not require developer tools, PowerShell modules, or a
pre-existing Flutter installation on the target machine. First-run model
acquisition is handled by the application after installation.

## 4. Build topology

The release runner is isolated from developer workstations:

1. Clean Windows x64 VM, no reused build cache.
2. Toolchain resolved from pinned versions and verified against the lockfile.
3. `flutter build windows --release` with the production entrypoint.
4. Native helper build and dependency staging.
5. Installer compilation and artifact normalization.
6. SHA-256 calculation, artifact inventory, and release upload.
7. Post-upload download check against the `latest` redirect.

The runner records the toolchain digest, Dart/Flutter revisions, native
dependency versions, and the final artifact hash. Those records stay in the
private build system; this repository carries only the artifact and its
checksum.

## 5. Integrity and provenance

Consumers should verify the SHA-256 published in the release notes before
executing the installer. A mismatch means the download is incomplete or the
artifact did not originate from the release runner.

Authenticode state, reputation telemetry, and SmartScreen behavior are tracked
out-of-band and can change independently of the artifact hash. Do not infer
signing state from the presence of a release in this channel.

## 6. Runtime layout

The installed application uses a per-user layout:

- Application root: `%LOCALAPPDATA%\Programs\Reelify`
- Model and runtime cache: `%LOCALAPPDATA%\Reelify\models`
- Project data: user-selected workspace paths
- Logs and diagnostics: `%LOCALAPPDATA%\Reelify\logs`

No system-wide services, kernel drivers, or machine-wide registry hives are
required for the default installation. Uninstalling the application removes the
application root; user project data and model caches are retained unless the
user explicitly clears them.

## 7. Compatibility matrix

| Component | Supported |
| :--- | :--- |
| OS | Windows 10 22H2, Windows 11 |
| Architecture | x64 (AMD64) |
| Graphics | Direct3D 11 capable; CPU fallback supported |
| Disk | Installer size plus model cache headroom |
| Network | Required for first-run model acquisition |

ARM64 Windows is not published through this channel. Running the x64 build
under emulation is unsupported.

## 8. Distribution behavior

- GitHub Releases is the origin; the website is the supported download entry
  point.
- `latest` always points at the newest stable tag.
- Release assets are write-once. A bad build is superseded, not silently
  replaced, unless the release is still in draft.
- Older stable releases remain downloadable for rollback and support.

## 9. Verification quickstart

```powershell
# Download the current stable installer
Invoke-WebRequest `
  -Uri "https://github.com/cipher-vault-hq/reelify_windows_releases/releases/latest/download/reelify_windows_setup.exe" `
  -OutFile "$env:TEMP\reelify_windows_setup.exe"

# Compare against the SHA-256 in the release notes
Get-FileHash "$env:TEMP\reelify_windows_setup.exe" -Algorithm SHA256
```

## 10. Non-goals

This repository does not provide source code, build scripts, SDKs, symbols,
private CI configuration, or support for modified builds. Issues and support
requests are handled through the official product channels, not through this
release endpoint.
