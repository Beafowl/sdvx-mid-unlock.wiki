# Adding songs to the game

We use a small helper called [ifs_layeredfs](https://github.com/mon/ifs_layeredfs), made by mon. It is one file, `ifs_hook.dll`. Once it is loaded, the game also reads a folder called `data_mods` and treats whatever is in there as part of the game. The game's own files are never touched. Remove the folder and the game is back to normal.

## Setting it up

1. Download `ifs_layeredfs_4.1.zip` (or a newer version) from the [releases page](https://github.com/mon/ifs_layeredfs/releases).
2. Copy `ifs_hook.dll` from there into the game's `contents` folder, next to `spice64.exe`.
3. Open `spicecfg.exe`, go to the **Options** tab and look for **Inject DLL Hooks**. Type `ifs_hook.dll` into that field.
4. Create a folder named `data_mods` inside `contents`, next to the `data` folder. If you use VoxCharger (next page), it creates this folder for you.

Next: [[Getting charts]]
