# Installation

## Requirements

- **macOS 15 Sequoia** or later
- A Mac with Apple silicon or Intel (the app is universal)

Nothing else is needed: FFmpeg is built into the app.

## Option 1: Homebrew (recommended)

If you use [Homebrew](https://brew.sh), install VideoCleaner with one command:

```bash
brew install --cask drzaphod85/tap/videocleaner
```

The app is placed in `/Applications`. Updates come with the rest of your Homebrew software:

```bash
brew upgrade --cask videocleaner
```

## Option 2: Download the DMG

1. Open the [latest release](https://github.com/drzaphod85/VideoCleaner/releases/latest).
2. Download `VideoCleaner-<version>.dmg` under **Assets**.
3. Open the DMG and drag **VideoCleaner** to **Applications**.
4. Start VideoCleaner from Applications or Launchpad.

The app is signed with a Developer ID and notarized by Apple, so macOS opens it without warnings.

> **Version 1.1.0 and older** were not notarized. If you install one of them, macOS blocks it the first time: open **System Settings › Privacy & Security** and click **Open Anyway**.

To update, download the new DMG and replace the app in Applications.

## Optional: MKVToolNix

[MKVToolNix](https://mkvtoolnix.download) is not required, but when it is installed VideoCleaner uses it for MKV files. It remuxes MKV files more cleanly and changes language tags in place in seconds.

```bash
brew install mkvtoolnix
```

The MKVToolNix app from mkvtoolnix.download also works: VideoCleaner finds it in `/Applications`. You can turn it off under **Processing › Tools › Use mkvtoolnix for MKV files**.

## Which FFmpeg is used?

VideoCleaner includes FFmpeg (an LGPL build with Apple's VideoToolbox hardware encoding). It picks a tool in this order:

1. A path you chose under **VideoCleaner › Settings… › Tools**
2. An installed ffmpeg (Homebrew, MacPorts or `PATH`), **if it is newer** than the built-in one
3. The built-in ffmpeg

The **Tools** section at the bottom of the **Processing** tab shows which one is in use, for example *ffmpeg 9.0.2 · built in*.

## Uninstalling

- **Homebrew:** `brew uninstall --cask videocleaner`. Add `--zap` to also remove settings and the preview cache.
- **DMG:** drag VideoCleaner from Applications to the Trash. Settings are stored in `~/Library/Preferences/io.github.drzaphod85.videocleaner.plist`, and preview files in `~/Library/Caches/VideoCleaner`.

## Building from source

See [Building from source](https://github.com/drzaphod85/VideoCleaner#building-from-source) in the README. You need Xcode 16 or later.
