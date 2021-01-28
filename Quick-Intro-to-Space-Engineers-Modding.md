# Creating a local mod
Simply create this path: **%appdata%/SpaceEngineers/Mods/\<YourModName\>/Data** (*%appdata%* is a valid path you can enter in folder explorer's address that leads you to your local user's *AppData/Roaming*).

Now in the Mods window in-game you can see this mod with a folder icon. That's also where you can upload mods to workshop.


# SBC (definition files)
These are text files in XML format that declare stuff like blocks, weapons, ammo, items, etc.

**Recommended editor**: Notepad++ with "XML Tools" addon, but default notepad works too.

In *\<Game\>/Content/Data* you'll find everything the game declares, you can copy any of the files there into your mod's Data folder and from there you can edit them.

**Do not edit the original SBC files**.


# Scripts/Programming (.cs files)
If you know at least the basics of C# language you can create scripts that can do all sorts of things to the game.

Scripts in mods must reside in *\<Mod\>/Data/Scripts/\<AnyFolderHere\>/\*.cs* and the game compiles the found .cs files upon world load.

**Recommended editor**: Visual Studio (community edition is free), see setup guide in the right side bar.


# Asset design (models, audio, textures, etc)
Game has a SDK available on Steam/Tools which contain the original .fbx files for models.

The SDK also has some commandline tools:
- *Tools/VRageEditor/Plugins/ModelBuilder/**mwmbuilder.exe*** which is required to pack fbx+xml+hkt into a .mwm file which can then be used in definitions and such.
- *Tools/TexturePacking/Tools/**texconv.exe*** for converting textures to/from .dds.
- *Tools/**xWMAEncode.exe*** to convert .wav to .xwm and vice-versa.

And some other ones that are GUIs for some of the above tools as well as other specialized tools.

For modelling/texturing with Blender see the SEUT addon for it: https://space-engineers-modding.github.io/modding-reference/tools/3d-modelling/seut.html