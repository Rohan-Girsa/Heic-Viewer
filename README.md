# HEIC Viewer

A fast, offline photo viewer for Windows that opens HEIC (iPhone) photos and other common image types. It also lets you sharpen and enhance photos and save them with a restorable backup of every original.

Your photos never leave your computer. The app works fully offline.

## Features

- **Opens many formats:** HEIC, HEIF, AVIF, JPG, PNG, WebP, GIF, BMP, ICO and SVG. Animated GIFs show only the first frame.
- **Folder browsing:** open one photo and flip through the rest of its folder with the arrow keys.
- **Zoom and pan:** mouse wheel, drag, double-click, fit-to-window, actual size, rotate and full screen.
- **Enhance panel:** auto enhance, fix blur (sharpen), brightness, contrast and saturation, with a hold-to-compare button.
- **Safe saving:** save as a new copy, or overwrite the original. Overwriting keeps a backup, and **Restore original** brings it back at any time.

## Install

### Option 1: Installer (recommended)

1. Run `HEIC-Viewer-Setup.exe`.
2. Follow the steps. No administrator rights are needed.
3. Choose whether to add a desktop shortcut and whether to list HEIC Viewer for HEIC files (and optionally other image types).

The default install folder is `%LOCALAPPDATA%\Programs\HEIC Viewer`. To remove it, use **Settings → Apps → Installed apps → HEIC Viewer → Uninstall**.

### Option 2: Portable

1. Unzip `HEIC-Viewer-win64.zip`.
2. Run `HEIC-Viewer.exe` inside the `HEIC-Viewer` folder.

Keep all the files in that folder together. To list the viewer under "Open with", run `Set-HEIC-Viewer-as-Open-With.bat` once.

### Windows warnings

The installer and app are not code-signed, so Windows SmartScreen may show "Windows protected your PC". Choose **More info → Run anyway** if you trust the file.

## Opening photos

- Double-click a photo, after choosing HEIC Viewer as the app for that file type (see below).
- Drag a photo onto the window or onto `HEIC-Viewer.exe`.
- Press **Ctrl+O** or click the folder button.

### Making HEIC Viewer the default for HEIC files

Windows does not let apps set themselves as the default. After installing:

1. Right-click a `.heic` file.
2. Choose **Open with → Choose another app**.
3. Select **HEIC Viewer** and tick **Always**.

## Keyboard and mouse

| Action | Control |
| --- | --- |
| Next / previous photo | Right / Left arrow, Page Down / Page Up, Space / Backspace |
| First / last photo | Home / End |
| Zoom | Mouse wheel, `+` / `-` |
| Pan | Drag with the mouse (when zoomed in) |
| Fit to window | `0` |
| Actual size (100%) | `1` |
| Toggle fit / 100% | Double-click |
| Rotate 90° | `R` |
| Full screen | `F` |
| Open file | `Ctrl+O` |
| Enhance panel | `E` |
| Save | `Ctrl+S` |

## Enhancing photos

Press `E` or click the sliders icon to open the **Enhance** panel.

- **Auto enhance:** adjusts levels, tone and a little color.
- **Fix blur:** applies sharpening tuned for soft photos.
- **Sliders:** auto enhance, sharpen, sharpen radius, brightness, contrast and saturation. Double-click a slider to reset it.
- **Hold: original:** hold the button to see the photo before your edits.
- **Reset:** clears all edits.

Sharpening makes a photo look crisper, but it cannot recover detail that was never captured. A very blurry photo will only improve a little.

If you move to another photo with unsaved edits, the app asks before discarding them. Rotating a photo counts as an edit and is included when you save.

## Saving and restoring

Press **Save…** (or `Ctrl+S`), choose a format (JPG, PNG or WebP) and quality, then pick one of:

- **Save as new copy:** you choose where it goes. The original is not touched.
- **Overwrite original:** replaces the file. Before the first overwrite, the original is copied into a backup.

### Restore original

After an overwrite, the Enhance panel shows **Restore original** for that photo. It puts the first original back, even if you overwrote the photo more than once.

### HEIC files

HEIC photos cannot be saved back as HEIC. Overwriting a HEIC saves a JPG, PNG or WebP next to it and moves the HEIC into the backup. **Restore original** brings the HEIC back and removes the edited file.

### Metadata

Photo metadata such as date and location is not kept in edited files.

### Where backups are stored

Backups are in `%APPDATA%\heic-viewer\originals`. Do not delete this folder if you rely on **Restore original**. When you uninstall, the installer asks whether to delete the backups, and the default is to keep them.

## Limits

- TIFF, RAW (including DNG) and PSD files are not supported.
- The Windows `.exe` shows the default Electron icon in File Explorer. Shortcuts and the window use the custom icon.
- Very large photos use a lot of memory while editing. A 12-megapixel photo is enhanced in about a second on a typical machine.

## Troubleshooting

**A photo won't open.** The message on screen names the file and the reason. If a HEIC file fails, send the message so the cause can be narrowed down.

**Double-clicking a HEIC file doesn't open the viewer.** Use **Open with → Choose another app → HEIC Viewer → Always**. If HEIC Viewer isn't listed, re-run the installer and keep the HEIC option ticked, or run `Set-HEIC-Viewer-as-Open-With.bat` for the portable version.

**Restore original isn't showing.** It appears only for photos that were overwritten from within HEIC Viewer and whose backup still exists.

## Technical notes

HEIC Viewer is an Electron app. HEIC decoding uses the browser's own decoder where available, then a built-in libheif engine. Enhancement runs in a background worker so the window stays responsive.
