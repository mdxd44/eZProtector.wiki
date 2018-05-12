### Will you implement blocking for [mod name]?

You can open an issue to suggest a mod to be added, although I can't give a guarantee that it will be added. Blocking a mod is a complicated process, requiring me to contact the mod authors, find out if there is a way to block and implement it. 

Also, here is a list of mods that won't be added to the plugin in the forseeable future:
* WorldDownloader (the author has published his own plugin [here](https://www.spigotmc.org/resources/world-downloader-api-wdlcompanion.19950/))
* LabyMod (the authors have published their own plugin [here](https://www.spigotmc.org/resources/labymod-server-api.52423/))
* JourneyMap (no way to currently implement blocking)

### Can you block [hacked client name]?

**eZProtector __can't__ block hacked clients**. Minecraft is Java based and there isn't any reasonable way to detect changes to a client, because anything you add to detect changes to the client can just be removed or disabled by the client. Same applies to mods. The reason mod blocking works at all is because the mod developers added features to support server owners, a mod which wants to remain hidden could just hide itself, just because Minecraft is Java-based.

### I have blocked [mod name] in the config yet players can still join!

The plugin is doesn't block most of the mods in version 1.7. Why? Because most of the mods blocked implemented a blocking feature when 1.8 came out. Also, it is not 100% guaranteed that eZProtector will completely block the mods, because anyone with a bit of Java knowledge can just remove the code that tells eZProtector that the mod exists.

### I get a lot of blank lines when I first log in. Why is that?

Some mods use block codes (which are invisible strings of text in the chat) to disable themselves, this is why you receive those blank messages. There isn't anything that can be done about it. If you are really annoyed by that, you can disable the mod blocking feature.

### I have blocked SmartMoving/Schematica/DamageIndicators and players can still join!

SmartMoving and Schematica blockings do not work in the latest release, since I was unable to contact the developers to get information on how to block the mods. I'll try to 