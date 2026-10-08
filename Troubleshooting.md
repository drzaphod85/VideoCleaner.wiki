# Troubleshooting

## Installation

**macOS says the app can't be opened.**
Version 1.2.0 and later are notarized and open normally. For older versions, open the app once, then go to **System Settings › Privacy & Security** and click **Open Anyway**. Or install the latest version with Homebrew, see [[Installation]].

**"ffmpeg was not found"**
FFmpeg is built into the app, so this should not happen. If you have chosen a path under **Settings › Tools**, clear the field to search automatically again, and click **Search Again**.

## Preview and playback

**The preview takes a long time for MKV files.**
MKV files can't be played by macOS directly, so VideoCleaner copies the video to a temporary MP4 the first time (without re-encoding). A large 4K file can take a minute. Next time it opens at once, until the app quits.

**The preview uses a lot of disk space.**
The preview copy is as big as the video, which can be over 30 GB for a 4K remux. It is deleted when the app quits. You can see the size and empty it at once under **Settings › Preview**.

**The preview is blurry or "Lower-quality preview" is shown.**
Some codecs (MPEG-2, VC-1, old DivX) can't be played by macOS. VideoCleaner then makes a smaller H.264 preview. Only the preview is affected. Your file is processed from the original.

**I chose another audio track but still hear the old one.**
If the menu shows *preparing 42 %*, the track is still being prepared and you hear the movie's main track meanwhile. Tracks are prepared in the background as soon as a movie is opened.

## Cutting

**Why is my video re-encoded?**
At least one kept part starts between keyframes. Click **Move Cuts to Keyframes**, or turn on **Snap to keyframes** before cutting. See [What is a keyframe?](Cutting-Video#what-is-a-keyframe).

**The cut is a little before or after where I put it.**
With **Snap to keyframes** on, cuts move to the nearest keyframe. Turn it off for frame-exact cuts. The video is then re-encoded.

## Tracks and subtitles

**A subtitle track wasn't saved as `.srt`.**
It is probably an image subtitle (PGS from Blu-ray or VobSub from DVD). These are pictures, not text, and can't become `.srt`. Keep them inside an MKV file instead, or convert them to text with an OCR tool such as Subtitle Edit.

**The audio track I unticked is still there.**
At least one audio track is always kept. If all tracks are unticked, all are kept.

**Change language tags only says it needs MKV.**
Language changes in place only work for MKV files. Turn the mode off and turn on **Convert to MKV**.

## Added audio tracks

**Automatic sync found no match.**
The two tracks probably don't share music and sound effects, for example a re-recorded soundtrack. Place the track by hand with **Place Start Here** and the offset buttons, and check by listening.

**The sync is right at the start but drifts later.**
Try another **Speed**. 25 → 23.976 (PAL) is the most common. If the offset jumps during the movie, the dub comes from a different edit, and no single offset can fit the whole movie.

## Processing

**A file was skipped with "The file is still being written".**
The file's size was changing, for example during a download. Wait until it is done and process it again.

**"The target already exists"**
With an output folder chosen, a file with the same name is already there. Move or delete it first.

**Something else went wrong.**
Open **Process › Show Log** (⌥⌘L) for the file. It shows every step and the exact error. Please [open an issue](https://github.com/drzaphod85/VideoCleaner/issues) with the log, the macOS version and, if possible, the output of **Show Commands**.
