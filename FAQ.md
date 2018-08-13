### The plugin doesn't load/is red in /plugins!

Chances are you haven't installed [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/). Do that now.

### Why did you remove WorldDownloader/LabyMod blocking?

I know you are probably sad that those got removed, but there is a very simple reason I did that - the mod authors already have great plugins which integrate with their mods much more deeply. Their plugins allow you to be much more flexible, by allowing you to disable individual features (and in the case of WorldDownloader, disabling the features instead of kicking the player!), and not all or none like it was with eZProtector. Also, since they're first-party plugins, if something is changed in the mod, an update for their plugins will come instantly, versus 1-3 days on eZProtector.

### What are the commands/permissions for this plugin?

The plugin only has one command - `/ezp` with an argument "reload" (so, `/ezp reload`)

All of the permissions can be found [here](https://github.com/DoNotSpamPls/eZProtector/wiki/Permissions)

### Will you implement blocking for [mod name]?

You can open an issue to suggest a mod to be added, although I can't give a guarantee that it will be added. Blocking a mod is a complicated process, requiring me to contact the mod authors, find out if there is a way to block and implement it. 

Also, here is a list of mods that won't be added to the plugin in the forseeable future:
* WorldDownloader (the author has published his own plugin [here](https://www.spigotmc.org/resources/world-downloader-api-wdlcompanion.19950/))
* LabyMod (the authors have published their own plugin [here](https://www.spigotmc.org/resources/labymod-server-api.52423/))
* JourneyMap (no way to currently implement blocking)
* ToroHealth (no way to currently implement blocking)
* Badlion Client (sent them an email, never got a reply)
* Any mod that doesn't have an English website.

### Can you block [hacked client name]?

**eZProtector __can't__ block hacked clients**. Minecraft is Java based and there isn't any reasonable way to detect changes to a client, because anything you add to detect changes to the client can just be removed or disabled by the client. Same applies to mods. The reason mod blocking works at all is because the mod developers added features to support server owners, a mod which wants to remain hidden could just hide itself, just because Minecraft is Java-based.

### I have blocked [mod name] in the config yet players can still join!

The plugin is doesn't block most of the mods in version 1.7. Why? Because most of the mods blocked implemented a blocking feature when 1.8 came out. Also, it is not 100% guaranteed that eZProtector will completely block the mods, because anyone with a bit of Java knowledge can just remove the code that tells eZProtector that the mod exists.

### I get a lot of blank lines when I first log in. Why is that?

Some mods use block codes (which are invisible strings of text in the chat) to disable themselves, this is why you receive those blank messages. There isn't anything that can be done about it. If you are really annoyed by that, you can disable the mod blocking feature.

### I have blocked SmartMoving/DamageIndicators and players can still join!

The SmartMoving block doesn't work in the latest release, since I was unable to contact the developer to get information on how to block the mod. I'll try to fix them for the next release, but I can't give any promises.

DamageIndicators has a blocking implemented, which is the same as other plugins which claim to block it, but I wasn't able to see it working in my test environment. If it works for you, great! If it doesn't though, there's not really much I can do - the mod has been abandoned since version 1.8.0
