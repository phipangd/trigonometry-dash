# Trigonometry Dash
aka Geometry Dash, but with more numbers

A collection of Cheat Engine tables for Geometry Dash, letting you explore and modify everything from gameplay physics and player state to level data and editor properties.

## What's included?

| Categories | Variables |
|---|---|
| **Gameplay** | level time, seed, tick index, speed, and game states |
| **Players** | P1/P2 position, velocity, rotation, gravity, gamemodes, and collision flags |
| **Levels** | Level ID, percentages, attempts, jumps, and song info |
| **Editor** | Object position, rotation, scale, groups, layers, and trigger properties |

And, of course, **Snap Dog**. Someone's gotta keep an eye on things. ;)

## How to use

1. Open Geometry Dash and [Cheat Engine](https://www.cheatengine.org/).
2. Open the `.ct` file that matches your game version.
3. Select the `GeometryDash.exe` process in Cheat Engine.
4. Expand the folders to inspect or change values.

Some pointers only work while you're playing a level or editing an object in the editor.

## Custom executable names

The tables are configured to work with the executable being named `GeometryDash.exe`. If your executable has a different name, you'll need to update the references in the table.

1. Open the .ct file in a text editor.
2. Press Ctrl + H to open Find and Replace.
3. Replace all occurrences of GeometryDash.exe with your executable's actual filename (e.g. GeometryDash21.exe).
4. Save the file and reopen it in Cheat Engine.
5. Select your game process as usual.

**Note:** This only changes the executable references. The table must still match your actual game version.

## Version support

For now, only the table for the latest version of Geometry Dash (2.2091) is available. I'm still working on improving the tables for older versions to bring them up to the same standard, and I'll release them here when they're ready.

## Credits

Special thanks to @ij9sardine_ (Discord) for creating the original Geometry Dash 2.113 and 2.2074 Cheat Engine tables.