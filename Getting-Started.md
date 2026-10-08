# Getting Started

This walk-through takes one movie from download to ready-for-Plex in a few minutes.

## 1. Open a file

Drag a video file onto the VideoCleaner window, or onto the app icon in the Dock. You can also use **File › Open Files or Folders…** (⌘O). Folders work too, including folders with subfolders.

The file appears in the list on the left. Select it.

## 2. Wait for the preview

- **MP4 and MOV** files play at once.
- **MKV and older formats** need a preview copy the first time. It is made without re-encoding and usually takes from a few seconds up to a minute for a large 4K file. The progress is shown in the player.

## 3. Look at the window

| Area | What it does |
| --- | --- |
| **File list** (left) | All open files and their status. |
| **Player** (middle) | Plays the selected file. Below it is the transport bar with play buttons, the time, the audio track menu and the keyframe counter. |
| **Timeline** (below the player) | Thumbnails, removed parts in red, and a lane with all keyframes. |
| **Cut buttons** (under the timeline) | Remove before/after, mark a part in the middle, jump between keyframes. |
| **Inspector** (right) | **Tracks** tab: this file's audio and subtitle tracks. **Processing** tab: options for all files. |
| **Action bar** (bottom) | Says what will happen to the file, and has the **Process File** button. |

Hide or show the inspector with the button at the top right.

## 4. Cut away what you don't want

To remove an intro, for example:

1. Play or drag to the point where the movie should start.
2. Press **Remove Before** (or the `[` key).

To remove the credits at the end, go to where the movie should end and press **Remove After** (`]`). Parts in the middle are removed with **Mark In** (`I`) and **Mark Out** (`O`).

See [[Cutting Video]] for details, especially about keyframes.

## 5. Choose tracks

Open the **Tracks** tab in the inspector:

- Untick the audio tracks you don't want, for example a commentary track.
- Tick the subtitles you want to keep.
- Fix any language marked as unknown (`und`) with the language menu next to the track.

See [[Audio and Subtitle Tracks]].

## 6. Check the options

The **Processing** tab holds the options that apply to every file, for example **Convert to MKV** and **Save selected subtitles as .srt**. The defaults suit Plex and Jellyfin. See [[Processing Options]].

## 7. Process

Read the line in the action bar at the bottom. It tells you what will happen, for example *cut away 2 parts (remux only) · save 2 subtitles as .srt*. Then press **Process File** (⌘↩).

Progress is shown in the file list. When the file is done, a green check mark appears. **Show Log** shows exactly what was done.

> The original is only replaced when the new file is complete and not empty. If something goes wrong, the original is left untouched.

**Tip:** if you want to see what would happen without changing anything, choose **Show Commands for Selected File**. See [[Batch Processing]].
