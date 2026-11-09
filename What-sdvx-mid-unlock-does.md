# What sdvx mid unlock does

[sdvx-mid-unlock](https://github.com/Beafowl/sdvx-mid-unlock) is a set of patches for spice2x.

## Song ID limit: 65535

This patch makes the game set aside room for 65535 songs instead of 3072, so the numbers 1 to 65534 all work. For custom songs that is basically unlimited.

## Custom Songs folder

With a few hundred custom songs, the song select gets messy. The custom songs are mixed into every folder, and the level folders stop being useful, because the levels of community charts often do not match what the game would give them.

This patch gives custom songs a folder of their own, named **Custom Songs**, with the sub-folders **ALL** and **LEVEL 1** to **LEVEL 20**. Songs in it are removed from every other folder, so the game's own folders look like they do in a stock game. The folder takes the place of the Contest folder.

The game needs to know which songs are custom. It uses a tag with the number 100 for that. In VoxCharger click **Tools**, then **Set mix tag…**, enter 100 and click **Save**. Every song of the mix gets the tag, and only tagged songs are moved. The game's own songs have no tag and stay where they are.

## High-score download: 4096 IDs per request

When the game starts, and again every 30 minutes, it downloads the high scores of all songs from the server. It asks for them 768 songs at a time, up to the highest music ID you have. With a few thousand custom songs that is dozens of requests, and if you card in while they are still running the game answers "server busy".

This patch makes the game ask for 4096 IDs per request instead and gives the game more room for the bigger answers, so the download is over after a few requests. Tick it together with the other two.

## Installing the patches

1. Open `spicecfg.exe`, go to the **Patches** tab and click **Import from URL**. Enter `https://beafowl.github.io/sdvx-mid-unlock` and click **Import**.
2. Tick **Song ID limit: 65535** and **High-score download: 4096 IDs per request**. If you use the tag, also tick **Custom Songs folder**.

For convenience, patches from [sp2xpatcher](https://github.com/eamuse/sp2xpatcher) are also included.

If your game version does not show up, it is not supported yet; the list of supported versions is in [SUPPORTED.md](https://github.com/Beafowl/sdvx-mid-unlock/blob/main/SUPPORTED.md).

Back to [[Home]]
