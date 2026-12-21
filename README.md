# ShotMint

![ShotMint — native screenshot, annotation, and pin-to-screen tool](./assets/og.jpg)

[简体中文](README.zh-CN.md) | [English](README.md)

ShotMint is a minimal, native screenshot and annotation tool for macOS and Windows. It lives in the tray: hit a shortcut, pick a window or drag a region, annotate right on the shot, then copy, save, or pin it on top — no main window, no separate editor.

![ShotMint selection overlay with annotations and floating toolbar](./assets/screenshot.png)

## Features

- **Native capture:** ScreenCaptureKit on macOS 14+, WGC/Win32 on Windows 10+.
- **Region and window selection:** hover to highlight a window and click to select it, or drag out a free-form region. Resize with eight edge and corner anchors, drag to move, and read the live logical size while you drag.
- **Floating toolbar:** an icon-only dark capsule that follows the selection and keeps clear of screen edges.
- **Rounded corners:** drag a slider (0–64 pt, capped at half the short side) for live preview. Selecting a window shows its detected radius; with unlike corners it shows the range. Four pixels outside the corners become transparent in copied, saved, and pinned images.
- **Annotation tools:** rectangle, ellipse, line, arrow, pen, highlighter, mosaic, eraser, text, magnifier, emoji, and hotkey keycaps. Lines and arrows snap to 45° with `Shift`; arrows also come as polylines (click to add corners, double-click, right-click, or `Enter` to finish).
  - Rectangle and ellipse default to a transparent fill; each button previews its border color on the ring and its fill color in the center, and the checkerboard swatch means transparent. If one side is already transparent, the previous color moves to the other side so the shape stays visible.
  - The highlighter draws freehand by default; switch to rectangle highlight for a borderless translucent block.
  - Mosaic covers a rectangle or a brush stroke, and can blur with a Gaussian instead of pixelating — one strength slider drives both.
  - Text supports font, size, bold, italic, and color. Double-click to re-edit, `Shift+Enter` for a new line.
  - Emoji opens a built-in panel (emoji, gestures, symbols, frequently used, plus automatic recents) — a system emoji picker cannot show on top of the fullscreen overlay. Selected text annotations can be extended directly.
  - Keycaps: pick the tool, click in the selection, then press the combination you want to show (e.g. `⌘⇧4`). Labels follow the platform (`⌘⌥⇧⌃` or `Ctrl/Alt/Shift/Win`), single keys work, double-click a keycap to re-record, and global shortcuts pause while recording (`Esc` cancels).
  - The magnifier can be a circle or a rectangle, at 2×, 3×, or 4×, with adjustable border color and width. It samples from the left midpoint of the frame — widen it to read more text, drag inside to move the sampled target, drag the frame outside the selection and back. Only the part inside the selection is exported. The chosen shape and zoom are remembered for the next shot.
- **Undo / redo:** covers both drawing and erasing.
- **Pin to screen:** a borderless always-on-top window you can drag, zoom with the scroll wheel, copy with `⌘/Ctrl+C`, and close with a double-click, right-click, or `Esc`.
- **Copy or save:** `Enter`, double-click, or `⌘/Ctrl+C` copies the PNG to the clipboard; `⌘/Ctrl+S` saves it as a file.
- **Nested capture:** `⌘⇧X` / `Ctrl+Shift+X` captures the current selection together with its annotations and toolbar.
- **Scroll capture:** grab a scrolling region manually or with auto-scroll, and stitch the frames into one tall PNG.
- **Repeat capture:** after framing a region, click the loop button in the toolbar to close the selection and show a floating control bar that re-grabs the same spot on every shortcut press. The first shot is always saved (and copied if you prefer), later shots follow the mode shown on the bar, and `Esc` exits repeat capture from anywhere.
- **Mouse pointer:** optionally keep the pointer position in the frame. It is baked in when the pixels are grabbed, so use a shortcut; it does not apply to single-window selection or stack in scroll capture.
- **Tray and shortcuts:** capture, scroll capture, repeat capture status, settings, and check for updates from the tray menu. Area, scroll, and nested shortcuts are configurable, and ShotMint can launch at login.
- **Local by default:** shots are never uploaded and there is no telemetry. Only release builds with updates configured contact their update source.
- **Signed updates:** when configured, ShotMint reads an Ed25519-signed manifest, verifies SHA-256, stages the replacement, and rolls back if a new build fails to start. Updates are always confirmed by you — never downloaded or installed silently.
- Available for macOS and Windows.

## Shortcuts

| Action | macOS | Windows |
| --- | --- | --- |
| Area capture | `⌃⌘X` | `Ctrl+Alt+X` |
| Scroll capture | `⌃⌘⇧X` | `Ctrl+Alt+Shift+X` |
| Nested capture (inside a shot) | `⌘⇧X` | `Ctrl+Shift+X` |
| Copy PNG and exit | `Enter` / double-click / `⌘C` | `Enter` / double-click / `Ctrl+C` |
| Save PNG | `⌘S` | `Ctrl+S` |
| Undo / redo | `⌘Z` / `⌘⇧Z` | `Ctrl+Z` / `Ctrl+Shift+Z` |
| Cancel input or exit capture | `Esc` | `Esc` |

Capture shortcuts can be changed or cleared in Settings.

## Platforms

- macOS 14 or newer (Universal build for Apple Silicon and Intel).
- Windows 10 1809+ (2004+ / Windows 11 recommended), 64-bit. WebView2 Runtime required.
