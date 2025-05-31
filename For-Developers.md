## Discord RPC Compatibility Guide

### Integration Instructions
To add Discord RPC compatibility to your V-Slice mod project, implement the following code in your **ScriptedSong's** `onCreate()` or `onSongLoaded()` event using:

```haxe
PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" + PlayState.instance.currentChart.album + ".png?raw=true";
PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
```

### Implementation Details

- **Event Options**: Use either [`onCreate()`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L661) or [`onSongLoaded()`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L627) - both work for this implementation
- **Scripted Class Options**: Use either [`ScriptedSong`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/ScriptedSong.hx) or [`ScriptedStage`](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/stage/ScriptedStage.hx) - both work for this method of implementation, but recommended would be to use `ScriptedSong` !

## Custom Asset Hosting
If you prefer to host your own assets, simply replace the base URLs:

```haxe
PlayState.instance.discordRPCAlbum = "https://your-domain.com/album-covers/" + PlayState.instance.currentChart.album + ".png";
PlayState.instance.discordRPCIcon = "https://your-domain.com/icons/" + PlayState.instance.currentChart.characters.opponent + ".png";
```

### Recommended Hosting Services
- **Free Options**: [Neocities](https://neocities.org), GitHub Pages, GitLab Pages
- **CDN Solutions**: Cloudflare, jsDelivr (for GitHub repos)
- **Cloud Storage**: Google Drive, Dropbox (ensure direct links)

## ⚠️ Mod Compatibility List
Want your mod featured in the official compatibility list? Open an issue on the repository with your mod name and it will be added to help other users discover Discord RPC-compatible mods!