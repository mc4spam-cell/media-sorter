# Changelog

All notable changes to **Media Sorter** are documented here.
This project adheres to [Semantic Versioning](https://semver.org/) and the
[Keep a Changelog](https://keepachangelog.com/) format.

## [1.3.2] — 2026-12-04

### Added
- **Mix photos and videos in the same grid.** The Photos and Videos tabs are
  now independent toggles — both on by default. Click either tab to turn that
  type off; the UI keeps at least one of the two on. The grid shows every file
  whose kind is enabled, and each thumbnail, the `R` / `G` / `S` shortcuts and
  the fullscreen viewer / OS player behave by the clicked file's own kind.
- **Batch rename: suffix and find-replace.** The `R` dialog on a multi-file
  selection now accepts an optional prefix, an optional suffix (inserted before
  the extension), and an optional plain-string find → with replacement, applied
  to the base name. The three run as one undoable batch.

### Fixed
- **Short videos no longer freeze on a single frame.** The thumbnail extraction
  now samples between four and twenty frames across the whole duration, varying
  the step rather than the count. The frame cache is refreshed on first open
  after this upgrade so videos cached under the old one-frame policy pick up
  the new stop-motion right away.

## [1.3.1] — 2026-10-20

### Fixed
- **Installing the `.deb` no longer reports an invalid MIME type**
  (`/usr/share/mime/packages/media-sorter.xml`). The image types now go only
  into the desktop entry (`linux.mimeTypes`), which is what registers "Open
  with"; the package no longer touches the system MIME database.
- **WebP rotation on Linux arm64.** The bundled ffmpeg of that platform has
  no WebP encoder; the app now uses the system ffmpeg instead (`sudo apt
  install ffmpeg`, which `install-ubuntu.sh` offers), and says so if none is
  installed.

### Changed
- `install-ubuntu.sh` installs the `.deb` from `/tmp`, which silences apt's
  harmless "Download is performed unsandboxed as root" notice.
- `scripts/release.sh` reports whether a system ffmpeg covers WebP, and
  reminds how to leave the "detached HEAD" state after building a tag.

## [1.3.0] — 2026-10-20

### Added
- **One release script for the four targets** (`scripts/release.sh`, also
  `npm run release` / `npm run build:check`): run it on each machine (Mac
  Intel, Mac Apple Silicon, Linux x86_64, Linux arm64); it checks PATH,
  Node/npm, the tag, runs `npm ci`, builds, verifies the package (version,
  `lib/`, ffmpeg architecture, WebP encoder) and uploads to the GitHub
  release. Replaces the per-architecture `release-*.sh`. `install-ubuntu.sh`
  now builds through it and supports arm64.

### Changed
- **Dependencies upgraded:** Electron 31.7.7 → 44.9.0 (Chromium 152),
  electron-builder 24.13.3 → 26.17.0, trash 7.2.0 → 9.0.0. The build
  configuration (`asar: false`, `afterPack`, `files`, `fileAssociations`,
  mac `artifactName`) is unchanged. The bundled `macos-trash` binary is now
  universal, so the trash runs natively on Apple Silicon.
- **macOS 13 (Ventura) or later is now required** (Electron 44; 1.2.x ran
  on macOS 10.15+).
- **Building needs Node.js 22.12 or later** (declared in `engines`);
  `install-ubuntu.sh` now installs Node 22.x.
- The folder picker (open folder, M / C destination) opens on the last
  folder picked in the session, else on the folder being browsed. Since
  Electron 43 it otherwise opened in Downloads.
- `npm audit`: no remaining vulnerabilities in runtime dependencies; 8
  moderate remain in electron-builder's download tooling (`sprintf-js` via
  `@electron/get` → `global-agent` → `roarr`), with no upstream fix yet.
## [1.2.1] — 2026-10-19

### Added
- **Rotate photos 90° with ← / →** (counter-clockwise / clockwise), in the
  viewer or on the whole grid selection, saved into the file and lossless:
  JPEGs get their EXIF orientation updated (instant, metadata kept), PNG/BMP
  pixels are rotated losslessly, WebP is rewritten as lossless WebP. The
  modification date is kept and Z undoes it. GIF and AVIF are not supported.

### Changed
- **↑ / ↓ navigate; ← / → now rotate** the photo (they used to navigate).
- Multi-selection ranges now use Shift+↑ / ↓ (← / → rotate).

### Fixed
- **Trashing a file whose name contains glob characters** (`*`, `?`,
  `{a,b}`, `[…]`) no longer sends other files to the system trash. Paths
  were expanded as patterns, so trashing `a*.jpg` (or its purge from the
  undo staging) also trashed `ab.jpg`. Paths are now always taken literally.

## [1.2.0] — 2026-10-18

### Added
- **Undo (Z).** The last 10 actions can be undone: trash,
  rename, prefix rename, move and copy. A burst (5 files trashed, 30 files
  moved) is undone in one go, and the restored files are selected. A trashed
  file is first parked in a hidden `.media-sorter-staging` folder next to it
  (instant whatever its size); it reaches the system trash, under its
  original name and location, once it leaves the undo history or when the
  app quits or relaunches (crash recovery). Read-only folders fall back to a
  direct, non-undoable trash.
- **Multi-selection.** Cmd/Ctrl-click toggles a file, Shift-click and
  Shift+arrows select a range, A selects all, Esc keeps only the
  current file. X trashes the whole selection (one confirmation, one undo).
  The selection survives re-sorting and type filters.
- **Batch rename by prefix.** R with several files selected adds a prefix to
  every name, with a live before → after preview; collisions get " (n)".
- **Move / copy to a folder (M / C).** Same-disk moves are instant; copies
  and moves to another disk stream with a progress bar and Cancel (Esc),
  after checking free space (plus a safety margin), and keep the file's
  modification date. Name clashes get " (n)".

### Changed
- **Click selects, double-click opens** a thumbnail (photo viewer or video
  player). Enter still opens the current file.
- In the fullscreen viewer, X/R/M/C act on the displayed photo only.
- Error toasts no longer show Electron's "Error invoking remote method"
  prefix.

### Fixed
- **Cmd/Ctrl + a shortcut now always does what the key alone does.** The
  default Electron menu (active even with the menu bar hidden, Linux
  included) used to grab Cmd/Ctrl+R (reloaded the app), Cmd/Ctrl+M
  (minimized the window), Cmd/Ctrl+Z/X/C/A and Cmd/Ctrl+0. Inside a text
  field these combos keep their editing meaning.

## [1.1.0] — 2026-10-17

### Added
- **Keyboard-shortcuts button.** An ⓘ button in the toolbar opens a dialog
  listing every shortcut; the always-on help footer is gone. Global keys are
  ignored while the dialog is open (Esc closes it).
- **Open a file from the OS "Open with".** Launching Media Sorter on an image
  (file association / right-click → Open with) loads the image's parent folder
  as the working folder, switches to the matching Photos/Videos mode, selects the
  file and opens the fullscreen viewer, so ←/→ walk the folder. Works on both
  macOS (`open-file` event) and Linux (command-line argument, including `file://`
  URIs). Image `fileAssociations` are declared so the entry registers on install
  (the Linux `.deb` registers it; the AppImage does not).

## [1.0.1] — 2026-06-06

### Fixed
- **External apps launched from the Linux AppImage** (VLC, GIMP, Shotcut) now run
  with a sanitized environment and fully detached. The AppImage runtime injected
  `LD_LIBRARY_PATH` and GTK/Qt/GStreamer plugin paths pointing at Electron's bundled
  libraries; child apps inherited them and loaded incompatible libraries, which caused
  misplaced video windows, an unresponsive VLC UI, crashes, and zombie processes.
  Launching now strips those variables (restoring any `*_ORIG`) and detaches the child
  into its own session.

## [1.0.0] — 2026-06-04

Initial release. A cross-platform (macOS + Ubuntu/Linux) Electron app to sort photos
and videos.

### Photos (`jpg` `jpeg` `png` `webp`)
- Thumbnail grid and a fullscreen viewer (black background, fit-to-window, no stretch).
- **Maximize** toggle: scale every fullscreen photo up to the largest size that fits the
  window (aspect ratio preserved).
- Trackpad **pinch / scroll to zoom** toward the cursor, drag to pan, double-click or `0`
  to reset.

### Videos (`avi` `mpg` `mpeg` `mkv`, plus optional `mp4` `mov` `m4v` `webm` `wmv` `flv` `3gp`)
- Thumbnail grid where each tile is an animated **stop-motion** — one frame sampled every
  60 s of video (fast ffmpeg keyframe seek), each shown for 1 s, looping.
- Click / `Enter` plays the video in the system default player.

### Browsing & keyboard
- Sort by **name** or **date modified**, ascending/descending.
- **Subfolders** toggle (recursive scan) and a **Types** menu to include/exclude extensions.
- Trackpad **pinch (Ctrl+scroll)** to resize grid tiles.
- Keys: `←/→` navigate · `Enter` fullscreen/play · `Esc` back · `X` trash (OS bin) ·
  `R` rename · `G` open photo in GIMP · `S` open video in Shotcut · `0` reset zoom.
- All preferences (sort, subfolders, maximize, enabled types, tile size) persist between launches.

### Packaging
- macOS `.dmg` and Linux `.AppImage` + `.deb` via electron-builder.
- Bundled `ffmpeg` (ffmpeg-static); OS trash via the `trash` package.

[1.3.1]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.3.1
[1.3.0]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.3.0
[1.2.1]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.2.1
[1.2.0]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.2.0
[1.1.0]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.1.0
[1.0.1]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.0.1
[1.0.0]: https://github.com/mc4spam-cell/media-sorter/releases/tag/v1.0.0
