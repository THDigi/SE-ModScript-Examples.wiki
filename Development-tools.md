A list of useful tools for the various aspects of SE modding:

* (Game build) [Profiler Build](https://github.com/malware-dev/MDK-SE/wiki/Advanced-Profiling-The-Game)  
An alternative game build of the game with profiling tools and a debug menu (<kbd>F12</kbd>, or <kbd>Alt</kbd>+<kbd>F12</kbd> to avoid steam screenshot) which allows you to see and tweak a lot of various things, like force a specific LOD level (Render -&gt; Lodding), properly edit hand positions on hand items, play around with planet atmosphere, environment light settings, etc.  
**WARNING:** there are some buttons that allow you to save changes (like hand items), these will overwrite game files, backup your game's Data folder before using those save buttons!

* (Visual Studio addon) [MDK / Malware's Development Kit](https://github.com/malware-dev/MDK-SE/wiki)  
For Programmable Block development, a VS addon that streamlines project creation, whitelist checking, merging files into one string, a minifier and more! The wiki is also very useful for guides for PB regardless if you use MDK or not.

* (Plugin) [MDK-Debug](https://github.com/malware-dev/MDK-Debug)  
For Programmable Block development, a plugin that allows debugging using Visual Studio, designed for MDK projects.

* (Mod) [Programmable Block DebugAPI](https://steamcommunity.com/sharedfiles/filedetails/?id=2654858862)  
For Programmable Block development, a mod that allows you to draw things in 3D aswell as print things to chat/HUD, for debugging purposes.

* (Program) [Sprite Builder](https://gitlab.com/whiplash141/spritebuilder/-/wikis/home)  
For Programmable Block development, a tool to help users design composite sprites and simplify the process of creating the code for displaying them. Using this tool, you can visually layout sprites how you want, then export your layout to C# boilerplate code.

* (Blender addon) [SEUT / SE Utilities](https://semref.atlassian.net/wiki/spaces/tutorials/pages/131411/SEUT+Installation+Guide)  
Helps with workflow for exporting models from blender to the game, also helps with making colliders, mountpoint design and even planet modding.

* (Program) [ILSpy](https://github.com/icsharpcode/ILSpy)  
A C# decompiler, very useful for learning more about how something works in the game (because its code is not obfuscated anymore), simply open the game's dlls from Bin64 and search/analyze away!

* (Program) [dnSpy](https://github.com/malware-dev/MDK-SE/wiki/Advanced-debugging-with-dnSpy)  
Similar to ILSpy above but with more features such as being able to decompile in-memory assemblies (like PBs and mods are in SE).  
Also has a debugger which is very valuable to debug running code of the PBs, mods and game aswell, can catch exceptions and pause the execution so you can explore the stacktrace, values of things, and can even identify stack overflow causes.

* (Program) [SEWT / SE Workshop Tool](https://github.com/Gwindalmir/SEWorkshopTool)  
A program that can publish mods/pbscripts/blueprints/etc to steam workshop and can also do it in bulk, amongst other features. It requires SE to be installed.

* (Program) [SEToolbox](https://github.com/mmusu3/SEToolbox)  
A save editor with various features for converting blocks to other kinds, converting 3D models and images to shapes usable ingame.

* (Mod) [Reload Definitions](https://steamcommunity.com/sharedfiles/filedetails/?id=2366234777)  
For sbc mod development, allows you to reload definitions in realtime to allow faster experimentation.

* (Plugin) [Particle Editor](https://github.com/THDigi/ParticleEditor)  
A plugin that adds a GUI-way of editing particles, ingame with live instant previewing.


* (Plugin) [Plugin Reloader](https://github.com/THDigi/PluginReloader)  
A very simple client plugin loader that can load them again with a hotkey, useful for developing plugins to try new code in realtime.

* (Plugin) [Mod Debug Build](https://github.com/austinvaness/ModDebugBuild)  
Allows attaching VS or other IDEs to the game to allow breakpoints for local mods.  
Additionally it unloads model data on world unload to no longer require a full game restart for model empties.