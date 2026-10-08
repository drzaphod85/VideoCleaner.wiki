# Plex and Jellyfin Tips

VideoCleaner was made to prepare files for media servers. These are the things that make the biggest difference.

## Use `.srt` files next to the video

Turn on **Save selected subtitles as .srt**. Files like `Movie (2002).sv.srt` are found automatically by Plex, Jellyfin, Emby and Infuse, and they show the right language in the player.

Text subtitles in SRT form also avoid **subtitle burn-in**: image subtitles (PGS) and styled subtitles (ASS) often force the server to transcode the whole video on TVs and streaming boxes. Plain SRT can be shown by almost every client without transcoding.

Turn on **Mark forced/SDH in the file name**, and forced subtitles (only the foreign-language parts) become `Movie.en.forced.srt`. Plex and Jellyfin can then show them automatically.

## Get the language tags right

The server picks the audio and subtitle track by language, based on each user's settings. A track tagged `und` (unknown) is never picked as "Swedish". Fix those tracks in the Tracks tab. **Change language tags only** does it in seconds for files that need nothing else.

## Keep only the audio you need

Each extra dub makes the file bigger and the audio menu longer. Put the languages you never use in **Remove languages**, for example `de, ru, it`. Keep commentary tracks if you like them, or untick them per file.

## Choose the default track

When you add a dub that should play first, turn on **Default track** for it. Plex and Jellyfin start with the default track unless the user has chosen otherwise.

## Use MKV

MKV can hold every codec and track type the servers support: TrueHD and DTS audio, PGS subtitles, chapters. **Convert to MKV** turns MP4 and old formats into MKV without re-encoding.

## Clean titles

VideoCleaner removes the container's title (often a release name such as `Movie.2002.1080p.BluRay.x264-GROUP`). The server then shows its own metadata instead.

## File names

VideoCleaner keeps the file name. Name your files the way the server expects before or after processing, for example:

```
Movies/Lilo & Stitch (2002)/Lilo & Stitch (2002).mkv
Movies/Lilo & Stitch (2002)/Lilo & Stitch (2002).sv.srt
TV/Show Name/Season 01/Show Name - S01E01.mkv
```

See the naming guides for [Plex](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/) and [Jellyfin](https://jellyfin.org/docs/general/server/media/movies/).

## Refresh the library

After processing, let the server rescan the library, or use **Refresh Metadata** / **Scan Library Files** on the item. Then new `.srt` files and changed tracks show up.
