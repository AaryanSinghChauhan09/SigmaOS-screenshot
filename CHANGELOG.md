# Changelog

## Unreleased

### Added

- real screenshot tool implementation closes gnome-screenshot gap (2026-12-11, `3851e86`)
- Add CONTRIBUTING.md (2026-12-02, `e694054`)
- Add SECURITY.md (2026-12-02, `3745897`)
- Add docs directory (2026-12-02, `f34c215`)
- Add CHANGELOG.md (2026-12-02, `25e5327`)
- Add Wiki documentation link to README (2026-11-24, `f496d6f`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `9c0f79d`)
- Add a Tokyo Night app icon (2026-11-11, `6bd878a`)
- Add --notify to announce saved captures with Open and Edit buttons (#197) (2026-10-25, `033c2d7`)
- Ctrl+Cut inserts a transparent band (2026-08-29, `de3dce8`)

### Fixed

- --help prints usage to stdout and exits 0 (2026-12-15, `2c9e592`)
- normalize SigmaOS identity in src/ (2026-11-27, `13a3a4f`)
- Fix the smoke suite's compiler warnings (2026-11-11, `5ec4434`)
- bound the optional focused-monitor lookup to 500 ms (2026-11-02, `67aeb36`)
- open a toast's Edit on the focused monitor (2026-11-02, `ce17fed`)
- skip an oversized clipboard format instead of giving up (2026-10-27, `bb352c6`)
- open the editor on the preview monitor (#165) (2026-10-27, `0cc5c03`)
- wait for redone op log snapshot (#194) (2026-10-27, `516d16f`)
- preserve unedited native pixel crops (2026-10-22, `882b214`)
- keep smoke artifacts in the build directory (2026-10-03, `6771b19`)
- run tesseract on one thread (#184) (2026-10-03, `9a556b3`)

### Changed

- standardize to GPL-3.0-or-later (2026-11-30, `d786e5f`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `4dd9409`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `69341c6`)
- Normalize identity: Omasnap → SigmaOS Screenshot (2026-11-24, `74f8af8`)
- SigmaOS fork branding (2026-11-23, `8e753f7`)
- Name the lint's config, so a package build finds it (2026-11-12, `567b5ff`)
- Title the editor window Screenshot too (2026-11-12, `09e4dd1`)
- Call the app Screenshot in the launcher (2026-11-12, `9759f29`)
- Bypass the desktop theme in the smoke suite, as main() does (2026-11-12, `8cd4799`)
- Fail the tests when ctest finds none (2026-11-12, `531bc4a`)
- Let CI's token only read the repository (2026-11-12, `1647239`)
- Say what bin/test's arguments do (2026-11-11, `70f41d4`)
- Take the version from the release tag and drop the changelog (2026-11-11, `54d63a7`)
- Queue the stitch result, and let Cancel work while stitching (2026-11-11, `108dcd1`)
- Stitch a scroll capture off the UI thread (2026-11-11, `6b8e2a4`)
