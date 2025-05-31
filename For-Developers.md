## Discord RPC Compatibility Guide

### Integration Instructions
Add Discord RPC compatibility to your V-Slice mod by implementing the following code in your **ScriptedSong's** `onCreate()` or `onSongLoaded()` event:

```haxe
PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" + PlayState.instance.currentChart.album + ".png?raw=true";
PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
```

## Implementation Options

### Event Methods
Choose either event method for your implementation:
- **`onCreate()`** - Executes when the song script is first created ([source](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L661))
- **`onSongLoaded()`** - Executes after the song data is fully loaded ([source](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/Song.hx#L627))

### Script Class Options
You can implement this in either:
- **`ScriptedSong`** ⭐ **(Recommended)** - Song-specific implementations ([source](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/song/ScriptedSong.hx))
- **`ScriptedStage`** - Stage-specific implementations ([source](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/play/stage/ScriptedStage.hx))

## Complete Implementation Example
```haxe
import funkin.modding.events.ScriptEvent;
import funkin.play.PlayState;
import funkin.play.song.ScriptedSong;

class YourSong extends ScriptedSong {
    function new() {
        super("songID");
    }

    override function onCreate(event:ScriptEvent) {
        super.onCreate(event);
        
        // Set Discord RPC album cover
        PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" 
            + PlayState.instance.currentChart.album + ".png?raw=true";
        
        // Set Discord RPC character icon
        PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" 
            + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
    }
}
```

## Custom Asset Hosting
If you prefer to host your own assets, simply replace the base URLs:

```haxe
PlayState.instance.discordRPCAlbum = "https://your-domain.com/album-covers/" + PlayState.instance.currentChart.album + ".png";
PlayState.instance.discordRPCIcon = "https://your-domain.com/icons/" + PlayState.instance.currentChart.characters.opponent + ".png";
```

### Recommended Hosting Services
- **Free Options**: [Neocities](https://neocities.org), GitHub Pages, GitLab Pages
- **CDN Solutions**: Cloudflare, jsDelivr
- **Cloud Storage**: Google Drive, Dropbox

### Asset Requirements
- **Naming**: Match your chart's album name and opponent character exactly
  * Album: For the album cover check the json name in: `data/ui/freeplay/albums/youralbum.json`
  * Small Opponent Icon: For the icon check the json name of your character: `data/characters/yourcharacter.json`
- **Access**: Ensure URLs are publicly accessible (no authentication required)

## ⚠️ Mod Compatibility List
Want your mod featured in the official compatibility list? Open an issue on the repository with your mod name and it will be added to help other users discover Discord RPC-compatible mods!