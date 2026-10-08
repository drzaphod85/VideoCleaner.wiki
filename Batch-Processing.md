# Batch Processing

VideoCleaner handles a whole season or collection as easily as a single file.

## Opening many files

- Drag **several files**, a **folder**, or a **folder with subfolders** onto the window or the Dock icon.
- Or use **File › Open Files or Folders…** (⌘O).

Folders are searched for video files in all subfolders. Every file gets its own row in the list.

## How the list works

- **Each file has its own cuts and track choices.** Select a file to edit it.
- **The rules in the Processing tab apply to all files**, for example which subtitle languages to keep. See [Rules for many files](Audio-and-Subtitle-Tracks#rules-for-many-files).
- Select several files with ⌘-click or ⇧-click to process or remove just those.
- Right-click a file for more: **Show in Finder**, **Process Only This File**, **Show Commands**, **Reset Cuts and Track Choices**, **Mark as Not Processed** (for a finished file) and **Remove from List**. Removing a file from the list never deletes it.

## Processing

The commands are in the **Process** menu.

| Command | Shortcut | What it does |
| --- | --- | --- |
| **Process File** | ⌘↩ | Processes the selected file |
| **Process All** | ⌘R | Processes every file in the list that is not done yet |
| **Process Selected** | ⇧⌘R | Processes the selected files |
| **Cancel processing** | ⌘. | Stops. Temporary files are removed and the current original is left untouched. |

Files are processed one at a time. The list shows progress and the result of each file: a green check mark when done, or a red mark when it failed or was skipped. Hover over the mark to see why.

When a batch is done, **Remove Finished from List** clears the finished files.

### Safety rules

- Work happens in temporary files. The original is only replaced when the new file is complete and not empty.
- **Files that are still being written**, for example by a download, are skipped. VideoCleaner checks whether the size is still changing.
- Converted originals go to the **Trash**. They are not deleted.
- If you quit during processing, VideoCleaner asks first. Quitting cancels the current file and leaves its original untouched.

## Dry run: Show Commands

**Process › Show Commands for Selected File** (⇧⌘K) shows exactly what would be done, without changing any file: every `ffmpeg` and `mkvmerge` command, the subtitle files that would be written, and which original would go to the Trash. The commands can be copied and run in Terminal.

## The log

**Process › Show Log** (⌥⌘L) opens a detailed log for the selected file: which tracks were removed, how each part was cut (on keyframes or re-encoded), which subtitles were saved and how their timing was shifted. Include the log when you report a problem.
