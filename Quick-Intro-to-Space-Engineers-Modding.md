<a id="top"></a>
* [Creating a local mod](#create-local-mod)
* [SBC (definition files)](#sbc)
* [Assets (models, audio, textures, etc)](#assets)
* [Scripts/Programming (.cs files)](#programming)
* [Visual Scripting Tool (VST, for scenarios)](#vst)
* [Plugins (.dll files)](#plugins)


<a id="create-local-mod"></a>
# Creating a local mod
([Back to top](#top))

Simply create this path: **%appdata%/SpaceEngineers/Mods/\<YourModName\>/Data** (*%appdata%* is a valid path you can enter in folder explorer's address that leads you to your local user's *AppData/Roaming*).

Now in the Mods window in-game you can see this mod with a folder icon. That's also where you can upload mods to workshop (but don't do that until you've actually tested it locally first).

If you're here to make a mod collection/empty mod, see: [Making mod collections and Custom world templates](Making-mod-collections-and-Custom-world-templates).


<a id="sbc"></a>
# SBC (definition files)
([Back to top](#top))

These are text files in XML format that declare stuff like blocks, weapons, ammo, items, etc.

**Recommended editor**: Notepad++ with "XML Tools" addon, but default notepad works too.

In *\<Game\>/Content/Data* you'll find everything the game declares, you can copy any of the files there into your mod's Data folder and from there you can edit them.  
**Do not edit the original SBC files**.

Some other things to know:
* Definition's Id (type&subtype) is what determines if you overwrite an existing one or add a new one. You can only use predefined TypeId but the SubtypeId can be made up and must be unique per type, as you can also overwrite other mod's things.

* Overwriting things is a very mixed bag depending on the definition:
  * Vast majority of definitions are going to act as if you removed the original one then added yours, therefore nothing is merged from the original.
  * Some definitions are partially additive, like blueprint classes, block categories, where you can append to a list of things.
  * Environment.sbc is the only one that is fully mergeable, the tags that you declare will be appended, so you can only declare skybox if you so wish without including anything else.
  * Some definitions are not meant to be modded at all, like ones from AssetModifiers folder as they don't have support for reading assets from mod folders and are also not mergeable, so avoid modding the existing ones. Adding new ones is not a problem (except for the fact that the game won't detect them in the color picker or wardrobe windows).

* The names of the .sbc files do not matter, what matters is ending in .sbc and its content. You can have all of the definitions in a single file if you so wish or you can have each definition in its own file aswell. (Warning: don't close and re-open the first 2-level tags in the same file, like \<Definitions\>, \<CubeBlocks\>, \<Blueprints\>, etc).

For more detailed guides you can look at guides on Steam hub for this game or SEMREF wiki, here's a few:
* [(SEMREF) Modding introduction](https://semref.atlassian.net/wiki/spaces/tutorials/pages/6161108/Modding+Introduction)
* [Starters guide to making SBC Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=2292841964)
* [Planets](https://web.archive.org/web/20220805181816/https://steamcommunity.com/sharedfiles/filedetails/?id=566387835)
* [Weather](https://steamcommunity.com/sharedfiles/filedetails/?id=2139821766) + has links to modding weather at the bottom.
* [Progression](https://steamcommunity.com/sharedfiles/filedetails/?id=1649148662)



<a id="assets"></a>
# Asset design (models, audio, textures, etc)
([Back to top](#top))

Game has a SDK available on Steam/Tools which contain the original .fbx files for models, as well as some commandline and GUI tools to convert from a format to another for textures, audio, fonts as well as their custom tool platform, VRageEditor, which can be started with the .bat files in its folder.

The game requires SBC definitions to point to assets. Adding a model/sound/texture to a relative folder won't do anything.
* Models are referenced by SBC of the blocks/components/items/etc that use them.
* Sounds are referenced by audio SBC which are then referenced by blocks/tools/weapons/etc.
* Model textures, model LODs, subparts, interactive areas, conveyor ports (and a few other specific things) are referenced by the model itself.
* Other textures can be linked by its relevant SBC like: icons, camera/turret overlays, spotlight beams, flares, HUD layouts, planetary clouds, etc.

To make models with Blender, a big workflow help would be the [SEUT addon](https://semref.atlassian.net/wiki/spaces/tools/pages/33261/Space+Engineers+Utilities).

The game supports .wav and .xwm for audio. SDK/Tools/xWMAencode.exe allows you to convert between these two formats.  
Perfect-loop sounds should be .wav, because the .xwm compression leaves gaps at the end.

For general help with assets, SBC or SEUT, ask in the *#modding-art-sbc* channel in [Keen's discord](https://discord.com/invite/keenswh).



<a id="programming"></a>
# Scripts/Programming (.cs files)
([Back to top](#top))

If you know at least the basics of C# language you can create scripts that can do all sorts of things to the game.

> This does not cover Programmable Block as that is not modding. Mod scripts have control over the entire game world while PB is just an ingame computer, as well as significant difference in how they're "installed".  
> If you are looking to make PB scripts then refer to a different wiki: [Quick Introduction to Ingame Scripts](https://github.com/malware-dev/MDK-SE/wiki/Quick-Introduction-to-Space-Engineers-Ingame-Scripts).

### A few key things
* Scripts in mods must reside in *\<Mod\>/Data/Scripts/\<AnyFolderHere\>/\*.cs* and the game compiles the found .cs files upon world load.  
The subfolder in Scripts is **important** because each file/folder there is compiled as an individual assembly.  
Also that subfolder name decides the Storage folder name (`<WorkshopId>.sbm_<FolderFromScripts>`) when using Write/ReadToLocalStorage().  
Highly recommended to use the mod name for that folder in Scripts, makes it easier to identify the mod in Storage.  

* There's a [whitelist of types](Whitelist-and-checking-it-outside-of-the-game) that mod scripts are checked against, you cannot use everything from C#/.NET and not even everything from SE's codebase either.  
This is for security reasons, the workshop needs to be safe and not allow modders to do harm to one's computer.  
There's an official API docs site too [keensoftwarehouse.github.io](https://keensoftwarehouse.github.io/SpaceEngineersModAPI/api/index.html) but it's not complete (for example MyGunBase is not there, but it's whitelisted).

* Highly recommended to use a C# editor (IDE) that can support adding .dll references for context awareness (intellisense).  
Visual Studio community edition is free, see [Visual Studio setup guide](Visual-Studio-Setup) in the right-side bar.  
Mind that Visual Studio Code is an entirely different thing and way harder to configure to get intellisense.

### After being set-up

See [Gamelogic and Session examples](https://github.com/THDigi/SE-ModScript-Examples/tree/master/Data/Scripts/Examples/BasicExample_GameLogicAndSession), read comments from both.

In the same github repo there's [various other examples](https://github.com/THDigi/SE-ModScript-Examples)! I sometimes add new stuff, you can see changes in the [commits page](https://github.com/THDigi/SE-ModScript-Examples/commits/master).  
And check out the other guides in the right-side bar in this wiki aswell.

For help finding your way around the API and other questions, ask in *#modding-programming* channel in [Keen's discord](https://discord.com/invite/keenswh).

### A few good-to-know things:

* You'll likely need to dig around the game code to see how things actually function (from the lack of detail in the docs).  
You can do so by using [ILspy or dnSpy](https://github.com/THDigi/SE-ModScript-Examples/wiki/Development-tools).  
Using them is just a matter of opening all .dll files from the game's Bin64 then search for something and dig around in it.  
Can also right-click -> Analyze things to see where they're read/called/assigned from which helps track things.

* Don't have `using` for Ingame namespaces, they'll cause you ambiguity errors and are mostly unnecessary because the modding interfaces already implement the PB ones (Ingame namespaces are used by programmable block).  
If you need something that's in those namespaces (like an enum returned by something) you can give it an alias like:  
`using MyShipConnectorStatus = Sandbox.ModAPI.Ingame.MyShipConnectorStatus;` (the left side can be whatever name you want)



<a id="vst"></a>
# Visual Scripting Tool (VST, for scenarios)
([Back to top](#top))

VST is primarily for scenarios.
Most of its things are available to modAPI (C#) so I've personally not dealt with VST much.

For more about it see:  
[Visual Scripting Tool (SpaceEngineersGame.com)](https://www.spaceengineersgame.com/visual-scripting-tool/)  
[Visual Scripting guide collection (Steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=1705051163)  

And for questions/help ask in the *#visual-scripting* channel on the [Keen's discord](https://discord.com/invite/keenswh).



<a id="plugins"></a>
# Plugins (.dll files)
([Back to top](#top))

These are basically C# programs attached to the game on launch, they don't obey any whitelist and therefore can do anything a normal program can do, both the awesome and the malicious things, so be weary what you run.

Major difference of plugins to mods, aside from having no limits, is that they have to be manually installed (via `-plugin` launch parameter) and can't be distributed using steam workshop or mod.io and such. There is however [Plugin Loader](https://github.com/sepluginloader/PluginLoader) plugin which aims to help with distribution and a bit of safety.

To make a plugin, the [VS setup is the same like for mods](Visual-Studio-Setup), then the primary entry point is to make a class and make it implement IPlugin, and then add the methods it asks for.

There's also IConfigurablePlugin which is designed for dedicated servers to show fields in the GUI, never used it so I cannot provide more details.