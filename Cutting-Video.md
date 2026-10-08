# Cutting Video

VideoCleaner removes parts of a video at the beginning, at the end and anywhere in between. When possible it does this **without re-encoding**: the video is copied as it is, so quality is untouched and a full-length movie is done in seconds or minutes.

## The player

- **Play/pause** with the space bar or `K`.
- **Step one frame** with ← and →.
- **Jump one second** with ⇧← / ⇧→, and **five seconds** with `J` / `L`.
- **Go to an exact time:** click the time display and type a time, for example `00:55,855`.

## The timeline

The timeline shows thumbnails of the video. Removed parts are red. Under the thumbnails is the **keyframe lane**, and at the bottom an overview bar showing which part of the file you are looking at.

**Zooming**

- Pinch on the trackpad, ⌘-scroll, or use the zoom slider and the `+` / `−` keys. Zooming is centred on the playhead.
- **Show Keyframes** (`Z`) zooms in until every keyframe can be seen and picked.
- `0` shows the whole file again.
- Scroll sideways to pan, or drag the window in the overview bar.

## What is a keyframe?

A video file stores a full picture only now and then, usually every 1–10 seconds. These pictures are **keyframes**. The frames in between only store what changed since the previous one.

A copy that starts on a keyframe is perfect. A copy that starts between keyframes would begin with frames that cannot be shown. That is why the position of your cuts matters:

| Where the kept part starts | What happens | Speed and quality |
| --- | --- | --- |
| **On a keyframe** | The video is copied (remux) | Fast, lossless |
| **Between keyframes** | The video is re-encoded so the cut is frame-exact | Slower, very small quality loss |

The audio is always copied. Only the start of each **kept** part matters. Where a removed part starts makes no difference.

### Seeing keyframes

- When you zoom in, every keyframe is shown as a **diamond** in the keyframe lane. The keyframe nearest the playhead is highlighted.
- **Clicking or dragging in the keyframe lane** always lands exactly on a keyframe.
- **Previous Keyframe** / **Next Keyframe** next to the cut buttons (or ↑ / ↓) jump between keyframes.
- The transport bar shows *Keyframe 12 of 2,345* when the playhead is on a keyframe, and *Between keyframes* otherwise.

### Avoiding re-encoding

- Turn on **Snap to keyframes** (above the timeline) and new cuts always land on keyframes.
- If a cut is between keyframes, the action bar warns: *A cut is between keyframes — the video will be re-encoded*. Click **Move Cuts to Keyframes** to move all cuts to the nearest keyframes.
- If you want a frame-exact cut, just process. Re-encoding uses the Mac's hardware encoder (VideoToolbox).

## Making cuts

| Button | Key | What it does |
| --- | --- | --- |
| **Remove Before** | `[` | Removes everything before the playhead |
| **Remove After** | `]` | Removes everything after the playhead |
| **Mark In** | `I` | Marks the start of a part in the middle |
| **Mark Out** | `O` | Marks the end of the part and removes it |
| **Undo This Cut** | ⌫ | Restores the removed part under the playhead |
| — | Esc | Cancels a pending Mark In |

- **Adjust a cut** by dragging its red handles.
- **Right-click a removed part** to undo it.
- **Clear Cuts** removes all cuts of the file.
- Turn on **Skip removed** to preview the result: playback jumps over the removed parts.

## Subtitles follow the cuts

Subtitles are re-timed to the exact positions of the kept parts, so they stay in sync whether the video is copied or re-encoded. This applies to `.srt` files and to subtitles kept in the video file. Lines in removed parts are dropped.
