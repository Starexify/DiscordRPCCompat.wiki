## Discord RPC Compatibility Guide

### Integration Instructions
To add Discord RPC compatibility to your V-Slice mod project, implement the following code in your **ScriptedSong's** `onCreate()` or `onSongLoaded()` event using:

```haxe
PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" + PlayState.instance.currentChart.album + ".png?raw=true";
PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
```

### Implementation Details

- **Location**: This code should be placed within a ScriptedSong event handler, specifically in either the [`onCreate()`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L661) or [`onSongLoaded()`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L627) event
- **Customization**: You can replace the GitHub URLs with your own hosting solution if preferred such as [Neocities](https://neocities.org)
- **Dynamic Assets**: The code automatically pulls album covers and character icons based on your chart data


## Custom Asset URLs

If you prefer to host your own assets, simply replace the base URLs:

```haxe
PlayState.instance.discordRPCAlbum = "https://your-domain.com/album-covers/" + PlayState.instance.currentChart.album + ".png";
PlayState.instance.discordRPCIcon = "https://your-domain.com/icons/" + PlayState.instance.currentChart.characters.opponent + ".png";
```

## ⚠️ Mod Compatibility List
Want your mod featured in the official compatibility list? Open an issue on the repository with your mod name and it will be added to help other users discover Discord RPC-compatible mods!