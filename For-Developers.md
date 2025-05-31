## Discord RPC Compatibility Guide

### Integration Instructions
To add Discord RPC compatibility to your V-Slice mod project, implement the following code in your **ScriptedSong's** `onSongLoaded()` event using:

```haxe
PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" + PlayState.instance.currentChart.album + ".png?raw=true";
PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
```

## Custom Asset URLs

If you prefer to host your own assets, simply replace the base URLs:

```haxe
PlayState.instance.discordRPCAlbum = "https://your-domain.com/album-covers/" + PlayState.instance.currentChart.album + ".png";
PlayState.instance.discordRPCIcon = "https://your-domain.com/icons/" + PlayState.instance.currentChart.characters.opponent + ".png";
```

## ⚠️ Mod Compatibility List
Want your mod featured in the official compatibility list? Open an issue on the repository with your mod name and it will be added to help other users discover Discord RPC-compatible mods!