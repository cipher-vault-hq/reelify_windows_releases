# Windows Release Checklist

Internal release-runner checklist. Not a support document.

## 1. Pre-build

- [ ] Version bumped in the Windows source tree.
- [ ] Changelog entry written and reviewed.
- [ ] Native dependency lockfile unchanged or intentionally updated.
- [ ] Model manifest and checksums unchanged or intentionally updated.
- [ ] Runner is a clean Windows x64 VM with no developer overrides.

## 2. Build

- [ ] `flutter build windows --release` completed without warnings promoted to
      errors.
- [ ] Native helpers built from the pinned toolchain.
- [ ] Runtime dependencies staged from the lockfile.
- [ ] Installer compiled with the production script.
- [ ] No debug symbols, test fixtures, or developer caches in the payload.

## 3. Verification

- [ ] Installer runs on a clean Windows profile.
- [ ] Application launches without developer tools installed.
- [ ] First-run model acquisition completes and survives restart.
- [ ] Import, caption, clip, export, and project reopen paths pass acceptance.
- [ ] Uninstall removes the application payload and preserves user data.
- [ ] SHA-256 recorded and cross-checked after packaging.

## 4. Publish

- [ ] Tag created as `vX.Y.Z`.
- [ ] Release titled `Reelify Windows x64 vX.Y.Z`.
- [ ] Asset uploaded as `reelify_windows_setup.exe`.
- [ ] SHA-256 added to release notes.
- [ ] Release marked `latest`.
- [ ] `releases/latest/download/reelify_windows_setup.exe` resolves to the new
      asset.
- [ ] Download the published asset once and verify the digest.

## 5. Post-publish

- [ ] Website download endpoint checked.
- [ ] Previous stable release retained for rollback.
- [ ] Support channel notified of the version and known limitations.
- [ ] Any failed candidate tag left unpublished or deleted.
