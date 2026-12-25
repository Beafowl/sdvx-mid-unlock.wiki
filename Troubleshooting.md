# Troubleshooting

## New songs missing

You updated the game, but the new official songs do not show up in the song list.

1. Close the game.
2. Delete the folder `data_mods\_cache` inside the game's `contents` folder.
3. Start the game again. The folder is rebuilt on its own.

Only delete `_cache`. Your custom songs are in the other folders inside `data_mods`.

This happens because [ifs_layeredfs](https://github.com/mon/ifs_layeredfs) combines the game's song list with your custom songs and keeps the result in `_cache`. It does not notice when a game update changes the game's own list, so the game keeps using the old one.
