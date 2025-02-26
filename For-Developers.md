### Info
If you want to add this mod in your V-Slice mod project, you can simply add in this Module event: [onSongLoaded()](https://github.com/FunkinCrew/Funkin/blob/main/source/funkin/modding/module/Module.hx#L106)
This snippet:
```haxe
PlayState.instance.discordRPCAlbum = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/album-covers/" + PlayState.instance.currentChart.album + ".png?raw=true";
PlayState.instance.discordRPCIcon = "https://github.com/Starexify/DiscordRPCCompat/blob/assets/icons/" + PlayState.instance.currentChart.characters.opponent + ".png?raw=true";
```
_Note: If you want another URL for the album and icon, you can just give your own instead._

## ⚠️ Important
If you want your mod to be added in the mod's compatibility list you can open an issue for that with the mod name and I will add them!