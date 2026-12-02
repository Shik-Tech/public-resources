## 1.1.6

### Improved
- The glide line under the header keeps moving while a side menu is open.
- When you edit a macro, a long value now scrolls instead of being cut off.
- The web editor can now show snapshot banks, ARRANGE, a knob's macros and the **FIRMWARE** and **STORAGE INFO** screens on the S32.

### Fixed
- Adding a device, duplicating a device or rack, creating a project or opening a project no longer restarts the S32 when its memory is full. It now says **MEMORY FULL** or **PROJECT TOO BIG TO OPEN** and what to do, and nothing changes. If the last project is too big at power-on, the S32 starts with an empty project and says so; your project stays in the Library.
- If **NEW PROJECT** can't create the project, your unsaved changes now stay.
- A side menu opened from another side menu now opens on the same side. A rack's **BYPASS** options open on the other side, so the rack menu stays visible, and a snapshot pad's side menu opens on the other half of the screen, so the pad stays visible.
- **Back** on the Knobs Grid now opens Perform on the knob you were on before, not the highlighted one.
- The web editor's "show on the S32" now stays on its screen when a project load or save finishes.
- Choosing a knob from the web editor while the S32 shows Perform now changes the knob shown.
