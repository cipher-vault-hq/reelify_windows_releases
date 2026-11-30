# Windows Artifact Specification

## Package identity

| Field | Value |
| :--- | :--- |
| Artifact class | Installer |
| Platform | Windows x64 (AMD64) |
| Subsystem | Windows GUI |
| Container | PE32+ |
| Packaging | Inno Setup |
| Asset name | `reelify_windows_setup.exe` |
| Channel | Stable |

## Installer behavior

- Default install root is per-user, not machine-wide.
- No elevation prompt is required for the default path.
- The installer stages the application payload, native helpers, and runtime
  manifests, then registers the uninstall entry for the current user.
- Existing user projects and model caches are not modified during upgrade.
- The uninstaller removes the application payload and leaves user-generated
  data in place.

## Payload layout

```
Reelify/
  reelify.exe
  data/
    flutter_assets/
    icudtl.dat
  runtime/
    helpers/
    ffmpeg/
  models/            (created on first run)
  logs/              (created on first run)
```

The release runner normalizes file ordering and timestamps inside the payload
before packaging so that unchanged inputs produce stable intermediate trees.

## Version surfaces

The version is written to three places during the release build:

1. The release tag (`vX.Y.Z`).
2. The installer metadata and application executable resource.
3. The in-app version string returned by the settings surface.

All three must agree before upload. A mismatch fails the release checklist and
the artifact is discarded.

## Integrity

- SHA-256 is calculated after the installer is finalized and before upload.
- The digest is published in the release notes.
- Partial or interrupted uploads are deleted, not resumed under the same asset
  name.
- The release runner verifies the uploaded asset size and digest through the
  GitHub Releases API before marking the release as complete.

## Compatibility notes

- Windows 10 22H2 and Windows 11 are the supported targets.
- The application requires a Direct3D 11 capable adapter for GPU acceleration.
- CPU inference remains available when GPU acceleration is unavailable.
- ARM64 is not a supported target for this artifact.
