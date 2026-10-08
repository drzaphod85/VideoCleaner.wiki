# Audio and Subtitle Tracks

The **Tracks** tab in the inspector shows every track in the selected file. Changes here only apply to that file.

## The File section

**Format**, **Duration**, the length **After cuts**, and the **Folder**. Click the folder to show the file in Finder.

## Video

Only the first video track is kept. Other video tracks, such as cover images, are removed.

## Audio

- **Untick** a track to remove it. At least one audio track is always kept. If you untick all of them, all are kept for safety.
- The **language menu** next to each track sets or fixes its language. Your favourite languages are at the top, and all others are under **More Languages**.
- Each track shows its codec and channels, for example *E-AC-3 · 5.1*, and its title if it has one.
- **Add Audio Track…** adds a track from another file. See [[Adding Audio Tracks]].

## Subtitles

- **Tick** the subtitles you want. What happens to them depends on the options in the **Processing** tab:

| Option | Ticked subtitles | Unticked subtitles |
| --- | --- | --- |
| **Save selected subtitles as .srt** on | Saved as `.srt` next to the video | Not saved |
| **Remove all subtitles from the video file** on | Removed from the video | Removed from the video |
| **Remove all subtitles from the video file** off | Stay in the video file | Removed from the video |

- **Text subtitles** (SRT, ASS, WebVTT, mov_text) can be saved as `.srt`.
- **Image subtitles** (PGS from Blu-ray, VobSub from DVD) cannot be turned into text. They can stay in an MKV file, but they are skipped when saving `.srt` files.
- Forced and SDH tracks are marked with a badge.

## Languages

Media servers choose audio and subtitles by language, so correct language tags matter.

- Tracks without a language (`und`) are highlighted, and the file list marks files that have such tracks.
- Choose the right language in the language menu.
- `.srt` files are named with the language: `Movie.sv.srt`, `Movie.en.forced.srt`.

**Only changing languages?** Turn on **Change language tags only** in the Processing tab. With MKVToolNix installed, MKV files are changed in place in seconds without rewriting the file.

## Rules for many files

The **Processing** tab has rules that are applied to every file you open:

- **Subtitles › Select languages**, for example `sv, en`. Only subtitles in these languages are ticked. Empty means all.
- **Audio Tracks › Remove languages**, for example `de, ru`. Audio tracks in these languages are unticked. Empty means all are kept.

You can still change the ticks for a single file in the Tracks tab. **Reset Tracks and Languages to the Rules** at the bottom of the Tracks tab undoes your changes for that file.

## Favourite languages

**VideoCleaner › Settings… › Languages** decides which languages are shown first in every language menu. The suggestion is based on the app's language and your region. In the Nordic countries it is the Nordic languages, English and German, with your own language first. Add languages, change the order with the arrow buttons, or click **Use Suggestion** to start over.
