# Creating a local mod
Simply create this path: **%appdata%/SpaceEngineers/Mods/\<YourModName\>/Data** (*%appdata%* is a valid path you can enter in folder explorer's address that leads you to your local user's *AppData/Roaming*).

Now in the Mods window in-game you can see this mod with a folder icon. That's also where you can upload mods to workshop (but don't do that until you've actually tested it locally first).


# SBC (definition files)
These are text files in XML format that declare stuff like blocks, weapons, ammo, items, etc.

**Recommended editor**: Notepad++ with "XML Tools" addon, but default notepad works too.

In *\<Game\>/Content/Data* you'll find everything the game declares, you can copy any of the files there into your mod's Data folder and from there you can edit them.  
**Do not edit the original SBC files**.

For a more detailed starting guide, see: [Starters guide to making SBC Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=2292841964)


# Asset design (models, audio, textures, etc)
Game has a SDK available on Steam/Tools which contain the original .fbx files for models, as well as some commandline and GUI tools to convert from a format to another.

For modelling/texturing with Blender see the SEUT addon for it: https://space-engineers-modding.github.io/modding-reference/tools/3d-modelling/seut.html

For general help with assets ask in the *#modding-art-sbc* channel in [Keen's discord](https://discord.com/invite/keenswh).


# Scripts/Programming (.cs files)
If you know at least the basics of C# language you can create scripts that can do all sorts of things to the game.

NOTE: This does not cover Programmable Block as that is not modding. Mod scripts have control over the entire game world while PB is just an ingame computer, as well as significant difference in how they're "installed".  
If you are looking to make PB scripts then refer to a different wiki: [Quick Introduction to Ingame Scripts](https://github.com/malware-dev/MDK-SE/wiki/Quick-Introduction-to-Space-Engineers-Ingame-Scripts)

Scripts in mods must reside in *\<Mod\>/Data/Scripts/\<AnyFolderHere\>/\*.cs* and the game compiles the found .cs files upon world load.  
Mind that there is a [whitelist of types](Whitelist-and-checking-it-outside-of-the-game) that mod scripts are checked against.

**Recommended editor**: Visual Studio (community edition is free), see [Visual Studio setup guide](Visual-Studio-Setup) in the right-side bar.

After you've picked and set up some editor, see [Gamelogic and Session examples](https://github.com/THDigi/SE-ModScript-Examples/tree/master/Data/Scripts/Examples/BasicExample_GameLogicAndSession), read comments from both.

In the same github repo there's various other examples, and check out the other guides in the right-side bar in this wiki aswell.

For help finding your way around the API and other questions, ask in *#modding-programming* channel in [Keen's discord](https://discord.com/invite/keenswh).


# Visual Scripting Tool (VST)
VST is primarily for scenarios.
Most of its things are available to modAPI (C#) so I've personally not dealt with VST much.

For more about it see:  
https://www.spaceengineersgame.com/virtual-scripting-tool/  
https://steamcommunity.com/sharedfiles/filedetails/?id=1705051163  

And for questions/help ask in the *#visual-scripting* channel on the [Keen's discord](https://discord.com/invite/keenswh).


# Plugins (.dll)
These are basically C# programs attached to the game on launch, they don't obey any whitelist and therefore can do anything a normal program can do, the awesome and malicious things.

Plugins cannot be easily distributed, the player/server must either install them manually or use a manager plugin which also must be installed manually to begin with (dedicated server has a plugin manager built-in the GUI).

To make a plugin, the [VS setup is the same like for mods](Visual-Studio-Setup), then the primary entry point is to make a class and make it implement IPlugin, and then add the methods it asks for.

There's also IConfigurablePlugin which is designed for dedicated servers to show fields in the GUI, never used it so I cannot provide more details.