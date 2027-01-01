# v1.1.91

- Fixed crash when entering editor (I couldn't be bothered to test my own mod before publishing it, don't blame me)

# v1.1.9

- Ported to 2.2091

# v1.1.8

- Renamed the `Use GD's grid space` option to `Small steps` for clarity
- Ported to 2.2081

# v1.1.7

- Added a popup informing about the user still using the old keybind

# v1.1.6

- Now using the optional [Custom Keybinds](https://geode-sdk.org/mods/geode.custom-keybinds) api (note: it's only available **on desktop**)

# v1.1.5

- Fixed that in the `waiting for selection` notification the keybind showed was the **default keybind** and not the currently set **keybind**
- Also fixed that the `Generated x color triggers` notification would show with the text `Generated 0 color triggers !!! (Should NOT happen btw)` even tho this should happen because of the <cb>`Generate only for selected objects`</cb> generator setting.

# v1.1.4

- Fixed a popup possibly showing on mobile when it shouldn't

# v1.1.3

- Made `Custom Keybinds` only a dependency on mac and windows (aka desktop)

# v1.1.2

- Changed the default keybind from `F10` to `F9` because [devtools](https://geode-sdk.org/mods/geode.devtools) uses `F10` as a default keybind on **MacOS**

# v1.1.1

- Fixed a bug where the "Waiting for selection" notification would still appear even after quitting the editor

# v1.1.0

- Added "Color trigger generator options" gui
- Removed "Show 'parsing level' notification" option
- Made the keybind not repeatable
- Now accepting `P1` and `P2` **built-in** colors

# v1.0.4

- Fixed the opacity not being set
- Added a setting to set `Legacy HSV` on generated color triggers
- Added the `prettify triggers` setting

# v1.0.3

- Optimizations
- Fixed Sdslayer name in `about.md` :3
- Fixed some bugs
- Removed a crash

# v1.0.2

- Added mod tags
- Added a mod description

# v1.0.1

- Mobile support
- Added a button to `EditorUI`

# v1.0.0

- Initial release
