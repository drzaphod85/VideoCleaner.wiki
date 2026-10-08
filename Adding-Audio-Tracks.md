# Adding Audio Tracks

Have a movie in English and a Swedish dub in a TV recording or another release? VideoCleaner can take the audio track from the other file, find exactly where it fits, and add it to your movie.

## 1. Add the track

Select the movie, then do one of these:

- In the **Tracks** tab, click **Add Audio Track…** under **Audio** and choose a file.
- Drag an audio file (AC3, E-AC3, DTS, MKA, M4A, AAC, MP3, FLAC, WAV…) onto the window or the Dock icon. It is added to the selected movie.

You can choose a **video file** as the source too. If it has several audio tracks, VideoCleaner asks which one you want.

The new track is listed under **Added Tracks**, with its own editor.

## 2. Name and language

- **Language:** taken from the track. If the track has none, VideoCleaner guesses it from the file name: `Movie.svenska.TV.ac3` becomes Swedish. Fix it with the language menu if needed.
- **Name:** follows the language, for example *Svenska*. Type another name if you like, for example *Svenska (TV)*.
- **Default track:** Plex and Jellyfin play the default track first. Turn it on if you want the dub to start by default.

## 3. Synchronize automatically

A dub almost never lines up by itself. The other release may start earlier or later, and TV recordings from Europe usually run **4 % faster** (25 frames per second instead of 23.976, the "PAL speed-up").

1. Under **Automatic Synchronization**, choose **Compare with**: one of the movie's own audio tracks, normally the original language.
2. Click **Synchronize Automatically**.

VideoCleaner decodes both tracks and compares the music and sound effects, which are the same in both versions even though the dialogue differs. A full-length movie takes about a minute. It uses Apple's Accelerate framework.

The result:

- **Found: offset −2.750 s, speed 25 → 23.976 (PAL)** — the offset and speed correction found. They are applied at once.
- **Certainty: high** — a clear match. **Certainty: low — listen and check** means you should listen before you process.
- **Checked at 8 places in the film: all within 12 ms** — the result is confirmed at several places in the movie.

If the offset changes during the movie, VideoCleaner warns that the dub probably comes from a different edit, for example a TV version with removed scenes. A single offset can then only be right for part of the movie.

If no match is found, the two tracks probably don't share music and effects. Place the track by hand instead.

## 4. Adjust by hand

Under **Placement**:

| Setting | What it does |
| --- | --- |
| **Offset** | Where the track starts relative to the movie, in seconds. Type a value, or nudge it with **−100**, **−10**, **+10** and **+100** ms. |
| **Speed** | **Unchanged**, or a frame-rate correction such as *25 → 23.976 (PAL)*. |
| **Starts › Place Start Here** | Moves the track so it starts at the playhead. |
| **Starts › Cut Before Here** | Drops the track's sound before the playhead, for example a TV channel ident, without moving the rest. |
| **Ends › Cut After Here** | Drops the track's sound after the playhead. |
| **Reset** | Shown when the track has been cut at the start or end. Removes those cuts. |

## 5. Listen in the player

Turn on **Listen in Player**. The movie's own sound is muted and you hear the added track, placed exactly as set, in sync with the picture. Check the lip sync in a scene with dialogue.

You can also switch tracks with the **audio menu** in the transport bar, or press `A` to step through all of the movie's own and added tracks. The movie's other tracks are prepared in the background as soon as the movie is opened, so switching is instant. If a track is still being prepared, the menu shows *preparing 42 %* and you hear the movie's main track meanwhile.

## 6. Process

The action bar shows *add 1 audio track*. Press **Process File**.

- The track is **copied unchanged** when possible: no speed correction, no cuts in the movie, and the format fits the container.
- Otherwise it is **re-encoded**: to **AC-3** (640 kbit/s for surround, 256 kbit/s for stereo) for surround and lossless sources, which TVs and media servers play everywhere, or to **AAC** for AAC, MP3 and Opus sources.
- The speed correction keeps the pitch natural: a PAL track slowed down to film speed also gets its original, slightly lower pitch back.
- Your cuts in the movie apply to the added track too.
