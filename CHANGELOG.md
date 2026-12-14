# Changelog

Changes in this fork, relative to upstream `main` (`fcb4a30`).

## Unreleased

### Added

- **Windows 10 support in the setup window.** `src/setup/window.rs` now uses a
  `WINDOWS_10` minimum of build **17763** (Windows 10 version 1809), the first
  release with the composition and notification APIs the app uses, instead of
  refusing anything below Windows 11 build **22000**. The "Trouble" page reuses
  the already-translated key `Not supported on this Windows build`, so no new
  translation is needed.

### Fixed

- **Icons drew as boxes on Windows 10.** `Segoe Fluent Icons` ships only with
  Windows 11; Windows 10 has `Segoe MDL2 Assets`. `Painter` now checks for the
  Fluent family through DirectWrite once (`OnceLock`), uses it when present and
  falls back to MDL2 otherwise. MDL2 has no form of two Fluent glyphs, so they
  are remapped: All Apps `E7C2` → `E71D`, Blocked `E733` → `F140`
  (`src/ui/painter.rs`). On Windows 11 both the family and the glyphs are
  unchanged.
- Added `windows_10_gets_its_own_glyphs` to lock the remapping in.

### Changed

- Removed the now-unused `PixelPerch needs Windows 11.` key from
  `src/i18n/lang/keys.txt` and all 11 language files (the setup no longer uses
  it). Keys and translations remain consistent.

### Docs

- `README.md`: the title now says Windows 10 and 11, and the install section
  requires Windows 10 version 1809 or newer (or Windows 11).
- `CLAUDE.md`: the project summary now says Windows 10 (1809 and newer) and
  Windows 11.

### Verified

- Windows 10 Pro 22H2 (build 19045): `cargo build` and `cargo build --release`
  succeed; `cargo test` reports **812 passed, 0 failed, 69 ignored**.
- The ignored `picture_settings` tests were run with `NP_SHOTS` set; the
  Settings sidebar renders real MDL2 glyphs, not boxes.
- The release build was installed to `app\`, starts, creates its overlay
  window at the top of the screen and embeds the PixelPerch icon in the exe.

### Notes

- The Visual Studio C++ toolset and Windows SDK are required to build (for
  `link.exe` and the resource compiler `rc.exe`); they are an environment
  setup, not a change in this tree. With the MSVC toolchain selected, a plain
  `cargo build --release` works.
- The Windows 11 code path is unchanged: it still uses `Segoe Fluent Icons` and
  the original glyphs.
