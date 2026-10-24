# Getting charts

The plan is to take a community chart and turn it into KFC's format. That is what VoxCharger does.

## VoxCharger

[VoxCharger](https://github.com/Beafowl/VoxCharger) is a Windows program that converts KSM/USC charts into KFC charts. This version is a fork of [SirusDoma's VoxCharger](https://github.com/SirusDoma/VoxCharger) with extra features, among them importing straight from ksm.dev, bulk imports, and the mix tag and starting ID options that you will see in the next pages.

### Setting it up

1. Set up ifs_layeredfs first, see [[Adding songs to the game]].
2. Download VoxCharger from its [releases page](https://github.com/Beafowl/VoxCharger/releases) and unzip it anywhere.
3. Start `VoxCharger.exe` and click **Choose game folder…**. Pick the game's `contents` folder, the one that holds `data` and `spice64.exe`.
   Alternatively, you can just put `VoxCharger.exe` next to `spice64.exe`, it will automatically use that folder.
4. Click **Mix**, then **Create…**, and give your mix a name, for example `custom`. VoxCharger creates `data_mods\custom` with everything it needs.

The next time you start VoxCharger, pick your mix above the song list.

### Adding songs

Click **Songs**. Then:

- **Add song › From URL…**: paste the link of a chart page on ksm.dev. The song is downloaded and converted.
- **Add song › From KSH…**: pick a `.ksh` file you downloaded yourself.
- **Add songs › From KSH folder…**: pick a folder full of charts, for example a whole pack. Every folder in it that holds `.ksh` files becomes one song.

### Good to know

- Back up your `data_mods` folder before trying things out. VoxCharger replaces and deletes files in there when you confirm a change.
- After playing a song, scores are sent to the server. Please make sure that the server allows sending scores of custom songs.
- You can not load an infinite amount of songs, but this restricition can be lifted, see the next chapter

Next: [[The song limit]]
