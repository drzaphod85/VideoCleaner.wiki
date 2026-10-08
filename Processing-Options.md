# Processing Options

## The Processing tab

The **Processing** tab in the inspector holds options that apply to **every file** in the list. They are remembered between launches.

### Mode

| Option | Effect |
| --- | --- |
| **Change language tags only** | Only the language tags you changed in the Tracks tab are written. Nothing else is done: no cuts, no track removal, no subtitle files. Needs MKV. With MKVToolNix the file is changed in place in seconds. |

When the option is off, files get full processing: subtitles, audio tracks, cutting and languages.

### Format

| Option | Effect |
| --- | --- |
| **Convert to MKV** | MP4/MOV files are remuxed to `.mkv` without re-encoding. MKV files are rewritten in place. When off, files keep their format: MP4 stays MP4. |
| **Move the original to the Trash after converting** | After a successful conversion, the original MP4 goes to the Trash. You can restore it from there. |

**Old formats** (AVI, WMV/ASF, FLV, MPEG/VOB, TS/M2TS, WebM, OGM, 3GP, RealMedia, DV) are always converted to MKV, without re-encoding.

### Subtitles

| Option | Effect |
| --- | --- |
| **Save selected subtitles as .srt** | Ticked text subtitles are saved as `.srt` next to the video, for example `Movie.sv.srt`. |
| **Remove all subtitles from the video file** | No subtitles are left inside the video. When off, ticked subtitles stay in the video and the rest are removed. |
| **Remove font and position tags** | Removes `<font>` and `{\an8}` tags from `.srt` files, so every player shows them the same way. |
| **Mark forced/SDH in the file name** | Names forced and SDH tracks `Movie.sv.forced.srt` and `Movie.en.sdh.srt`. Plex, Jellyfin, Infuse and others understand this. |
| **Select languages** | Which subtitle languages are ticked in new files, for example `sv, en`. Empty means all. |

### Audio Tracks

| Option | Effect |
| --- | --- |
| **Remove languages** | Audio tracks in these languages are unticked in new files, for example `de, ru`. Empty means all are kept. At least one track is always kept. |

### Output

| Option | Effect |
| --- | --- |
| **Save to › Same folder as the source** | The cleaned file replaces the original, and `.srt` files are saved next to it. |
| **Save to › a folder** | Choose a folder with **Change…**. Cleaned files and subtitles are saved there. The original stays where it is, unless it is converted and **Move the original to the Trash after converting** is on. If a file with the same name already exists in the folder, the file is skipped. |

### Tools

| Option | Effect |
| --- | --- |
| **Use mkvtoolnix for MKV files** | Uses MKVToolNix for MKV files when it is installed. Shown greyed out when it is not installed. |

The section also shows which ffmpeg is used, for example *ffmpeg 9.0.2 · built in*.

## Settings

Open **VideoCleaner › Settings…** (⌘,).

| Section | What you can do |
| --- | --- |
| **Tools** | Choose paths to `ffmpeg`, `ffprobe`, `mkvmerge`, `mkvextract` and `mkvpropedit`. Leave the fields empty to search automatically. **Search Again** looks again after you install something. |
| **Languages** | Your favourite languages, shown first in every language menu. **Use Suggestion** restores the suggestion for your language and region. |
| **Preview** | How much space the preview cache uses. MKV files are copied to a temporary MP4 so they can be shown. The cache is emptied when the app quits, or at once with **Empty Cache Now**. |
| **About** | Version, licence and links. |
| **Third-Party Software** | FFmpeg and MKVToolNix, their versions and licences. |
