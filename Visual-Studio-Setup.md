First, get the tool from: [visualstudio.microsoft.com](https://visualstudio.microsoft.com).

The community edition is **free**, which requires a (also free) Microsoft account login to continue to work after 30 days, tiny price to pay for the huge amount of help this tool provides.

**NOTE:** "Visual Studio Code" is a completely different tool, this guide is for Visual Studio, 2019 community edition in particular but it should work for slightly older or newer versions aswell.

# Installation

Workloads: **.NET Desktop development**

Optional components must contain **.NET Framework 4 - 4.6 development tools**

Everything else is up to you.

# Creating solution/project

1. Create a new project, **Class Library (.NET Framework)** for C#, click Next, then pick Framework: **.NET Framework 4.6.1**

What folder you pick is up to you, it can go in the mod's root folder just fine as long as you don't publish that particular folder and copy to a clean one instead.

Once done, click Create.

2. Build > Configuration Manager then click top-right on "Active solution platform" and \<New...\>, then pick x64 platform and OK.

3. Project > Add Referrence, Browse, navigate to Space Engineers' Bin64 folder and add:
    - netstandard.dll
    - ProtoBuf.Net.Core.dll
    - Sandbox.Common.dll
    - Sandbox.Game.dll
    - Sandbox.Graphics.dll
    - SpaceEngineers.Game.dll
    - SpaceEngineers.ObjectBuilders.dll
    - VRage.dll
    - VRage.Game.dll
    - VRage.Input.dll
    - VRage.Library.dll
    - VRage.Math.dll
    - VRage.Render.dll
    - VRage.Render11.dll

4. Optional: Open the References in the solution explorers and select all of them (except Analyzers), right click > Properties then click the down arrow for Copy Local and set it to False.

![Copy Local in VS](Assets/CopyLocal.jpg)


5. Optional: Since SE mods only allow C# 6 features you should set project to use C# 6, however VS2019 no longer allows easily setting language version and has a link pointing to: https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version or if you use VS2017 or older: https://www.codeproject.com/Tips/865579/How-to-change-targeted-Csharp-version-in-Visual-St

***

And now you can pretty much start programming your mod!

You can also make this project a template so you can speed up future projects creations, in Project -> Export Template.

# Next steps

[Gamelogic and Session examples](https://github.com/THDigi/SE-ModScript-Examples/tree/master/Data/Scripts/Examples/BasicExample_GameLogicAndSession)

And in the same github repo there's various other examples, explore away!

Check out the other guides in the right-side bar aswell.

For help finding your way around the API and other questions, ask in *#modding-programming* channel in [Keen's discord](https://discord.com/invite/keenswh).