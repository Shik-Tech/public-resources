## 1.1.9

### New
- Knobs, racks and LFOs can now glide to a snapshot at the same time, each with its own **FADE TIME**.
- Take over a glide by hand: hold **Select** on the pad and turn, or use the bank's **MORPH** knob.
- **TAKE** works during a glide and stores what you hear at that moment.
- Manual: https://s32-manual.shik.tech/snapshots/morph
- Manual: https://s32-manual.shik.tech/snapshots/lanes

### Improved
- **ARRANGE** stays on the beat: all banks of a row change together, also at fast tempos.
- In **ARRANGE**, a glide is never longer than its row.
- **ARRANGE** keeps playing while you save, copy or transfer a project.
- When you can't edit snapshots or format the microSD card right now, the S32 says why.
- **NEW PROJECT** and **SAVE AS** say why the microSD card can't be used.
- **SAVE AS** and duplicated racks get a number: **NAME 2**, **NAME 3**.
- **RETAKE** keeps the snapshot's name.
- The S32 shows **READING MICROSD** while it reads the card at power-on.

### Fixed
- Some saved projects would not open again. They open now, without saving them again.
- Removing a device or clearing a rack right after a snapshot recall could restart the S32.
- Fast Delay echoes looping through racks could restart the S32.
- With **SOURCE** on **INTERNAL**, incoming MIDI clock and Start no longer affect the S32's clock.
- A project opened from the microSD card at power-on uses its saved tempo and clock setting.
- Pads could recall the wrong snapshot after a save to the microSD card and a project that failed to open.
- Swapping two rack snapshots during a save now swaps their sounds too.
- The project list keeps its order after you delete a project.
- Some knobs could wait for **PICKUP** even though their menu has no **PICKUP** setting. They now respond right away.
