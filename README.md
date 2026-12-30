# Aura Cursor - Trails & Click FX

A customizable Windhawk mod that adds animated cursor trails, procedural click effects, and neon animated system cursors to Windows.

Public page: https://amix4all.github.io/aura-cursor-fluid-trail/

![Aura Cursor demo: neon trails, click effects, drag badge and music reaction](https://raw.githubusercontent.com/amix4all/aura-cursor-fluid-trail/master/aura-cursor-fluid-trail/demo_cursor.gif)

## Features

- Customizable three-color neon trails
- Multiple trail styles
- Click animations and particle effects
- Animated pointer designs with a transparent outline (optional soft tint or dark glass fill)
- Darkwave neon default palette: magenta, ultraviolet and cyan
- Ready-made color presets (Darkwave, Synthwave, Cyberpunk, Vaporwave, Aurora, Neon Fire, Ghost Ice) plus fully custom colors
- Normal Windows cursor over taskbar and Alt+Tab previews, so the pointer never disappears
- Automatic pause in fullscreen games and presentations
- Support for `pt-BR`, `pt-PT`, French, German, Italian, and Spanish

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Open the Windhawk mod editor.
3. Install the contents of [`aura-cursor-fluid-trail.cpp`](./aura-cursor-fluid-trail/aura-cursor-fluid-trail.cpp).
4. Enable the mod and adjust the settings.

## What's new in 2.18

- Bigger tray menu: color palette, trail style, trail start point, click animation, pointer size, animated pointer, music reaction, seasonal theme and smart helpers. Choices made there are remembered after a restart, and one entry undoes them all. The menu follows the light or dark mode of Windows.
- New **Trail Start Point** setting, also in the tray menu: the trail now leaves the bottom of the pointer by default, so it does not cover the text you are pointing at. It can also start in the middle or at the tip.
- Where the normal Windows cursor is shown (taskbar previews, fullscreen and administrator windows), it is now your real cursor, with its own size, smooth edges and animation, instead of a rough copy.
- The visualizer now makes the whole outline of the pointer ripple with the music, not only its corners.

## What's new in 2.17

- Fixed an Explorer crash that could happen when two installed copies of the mod were swapped, or when it was unloaded.
- The drag badge now stays visible for the whole drag ("Dragging", or Copy/Move/Link while a key is held), also for folders and files with a hidden extension. Pressing Esc hides it.
- The file type label now works in Explorer's details view.
- The control name (Ctrl+Shift) now also appears when the mouse is already resting.
- New **Tray Icon** setting: the triangular pointer (default) or the classic arrow.
- Fewer accessibility queries to other apps: outside File Explorer they wait until the mouse slows down.
- Steadier switching between the neon pointer and the Windows cursor when settings change.
- Long trails are never mistaken for a fullscreen app, which would hide an auto-hide taskbar.

## What's new in 2.16

- Music reaction: the pointer, glow and trail pulse with the audio that is playing (loudness only, nothing is recorded); toggle in settings or in the tray menu.
- File type label (extension) next to the cursor over files in File Explorer, desktop and file dialogs.
- Caps Lock badge and "shake to find" (shake the mouse to enlarge the pointer).
- Seasonal and festive themes (spring, summer, autumn, winter, New Year, Valentine's, Carnival, Easter, Halloween, Christmas) with matching colors, trail and click animation; Automatic mode follows the date.
- Generated neon tray icon in your palette colors.
- Info badges: held keys, keyboard language, copy/move/link while dragging, not-responding warning, window size, click counter, monitor change, app and control info (Ctrl+Shift), color picker copied on release (Ctrl+Alt), time/date/battery (Ctrl+Shift+Alt), shortcut feedback (Copied, Pasted, Select all, Print...), file operation progress, drive connected/removed, charger and low battery, network, notifications, microphone/camera in use, volume changes and a focus timer in the tray menu.
- Settings are now grouped into sections (Colors, Trail, Click effects, Animated pointer, Music reaction, Smart helpers, Seasons, Behavior). Settings keys changed to `group.Name`, so settings from older versions reset to defaults.
- Missing fr/de/it/es translations completed; dwmapi and string settings use the Windhawk-recommended APIs.

## What's new in 2.15

- The mod is now a Windhawk tool mod: it runs in its own `windhawk.exe` process and Explorer only hosts one small window, so it no longer loads inside other programs.
- Exiting from the tray, disabling the mod or killing the process always restores your real cursors, and nothing stays on screen after Exit.

## What's new in 2.14

- The mod now loads only in `explorer.exe` and no longer hooks `SetCursor` in other processes. Cursors that apps draw themselves are left alone.
- Exiting from the tray menu or restarting Explorer always restores your real Windows cursors. The tray icon comes back after an Explorer restart.

## What's new in 2.13

- New **Color Preset** setting with 7 ready-made neon palettes. Choose **Custom** to keep using the three color pickers; presets never erase the colors you saved.

## What's new in 2.12

- Default colors are now a darkwave neon palette (`#FF2BD6`, `#7B2FFF`, `#00E5FF`). Colors you already saved are kept; reset them in the mod settings to try the new ones.
- "Outline + rotating gradient" is transparent again. The new **Pointer Fill** setting offers Transparent (default), Soft color tint, or the previous Dark glass.
- Fixed the pointer disappearing over taskbar thumbnails and Alt+Tab previews (**Native Cursor on Taskbar Previews**). The overlay is also excluded from Windows Peek.
- New **Pause in Fullscreen Apps and Games** option: hides effects and gives the normal cursor back while a fullscreen game or presentation runs.

## Languages

- English
- Portuguese (Brazil)
- Portuguese (Portugal)
- French
- German
- Italian
- Spanish

## Author

- [AMIX4ALL](https://github.com/amix4all)
