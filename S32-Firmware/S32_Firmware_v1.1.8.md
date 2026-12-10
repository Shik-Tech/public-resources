## 1.1.8

### Improved
- **COMPACT STORAGE** now runs until it is done. Its progress only moves forward, and **CANCEL** or **Back** stops it and keeps the work already done.
- **STORAGE INFO**: **INTERNAL** now adds up: used plus **FREE** is the total. When the free space is split into pieces too small for your project, **STORAGE INFO** shows **RUN STORAGE COMPACTION** under the bar.
- When the open project has changes that are not saved, **COMPACT STORAGE** now asks **SAVE THE PROJECT FIRST?** with **CANCEL**, **DISCARD CHANGES** and **YES**. If the save needs the space that compacting makes, the S32 compacts and then saves for you.
- When a save has no room, the message now says what to do: **STORAGE IS FULL** with **DELETE A PROJECT TO MAKE ROOM.** or **SAVE THE PROJECT, THEN TRY AGAIN.**, or **NOT ENOUGH SPACE** with **RUN STORAGE COMPACTION TO MAKE ROOM.**
- On **INTERNAL**, the S32 now keeps a small block free so it can tidy up its storage. The total in **STORAGE INFO** leaves that block out.
- At power-on the S32 now opens the project you opened last, whether it is on **INTERNAL** or on the microSD card. If the card's last project is not there, the last project in the S32 opens and the S32 tells you.
- The Library now lists every project, also past 255 (internal and microSD together), and each one opens from the panel.

### Fixed
- Saving and loading projects no longer stops with a storage error when the S32 is very busy with MIDI, for example with heavy feedback chains.
- Updating a project from firmware 1.0 no longer fails when one rack snapshot is damaged. The S32 repairs the snapshot when it can, otherwise empties only that snapshot, and tells you with **PROJECT UPDATED** and the number of snapshots repaired or not readable.
- **MIGRATE ALL PROJECTS** now waits for the microSD card to be ready instead of marking its projects as failed, and shows **MICROSD NOT READY - TRY AGAIN** if the card does not answer within 30 seconds. Failed updates now say what to do next.
- **FORMAT STORAGE** on a microSD card now works even when the open project is very large, and tells you what to do if the format can't run or fails. Your unsaved changes are kept unless the format erased the project you have open.
- Pickup: a knob recalled at the very bottom or top of its range now catches when you turn it to that end. The value turns bright, the pickup tick goes away, and a MIDI macro sends its value once (unless an LFO is running on it).
- The open project no longer shows wrong snapshots after an unfinished **COMPACT STORAGE**.
