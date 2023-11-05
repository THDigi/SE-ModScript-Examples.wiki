If you landed here without first seeing [Quick Intro to SE Modding](https://github.com/THDigi/SE-ModScript-Examples/wiki/Quick-Intro-to-Space-Engineers-Modding) then I highly recommend first reading that, there's important information on the scripting section.

***

First, get the tool from: [visualstudio.microsoft.com](https://visualstudio.microsoft.com).

The community edition is **free**, which requires a (also free) Microsoft account login to continue to work after 30 days, tiny price to pay for the huge amount of help this tool provides.

**NOTE:** "Visual Studio Code" is a completely different tool, this guide is for Visual Studio, 2019 community edition in particular but it should be similar for newer or even older versions.

# Installation

Workloads: **.NET desktop development**

In *Individual Components* tab above, have **.NET framework 4.8 targetting pack**.

Everything else is up to you.

# Creating solution/project

1. ## Create a "Class Library" project

The .NET standard/core one:

![](Assets/NewProject.png)

You might've noticed we're not making a .NET Framework project, that's because we also want the newer .NET SDK .csproj format which is nicer to use in some ways, but it also makes it way easier to use the MDK2 mod analyzer.

2. ## In the 2nd window it's up to you

A few things to be aware of:
- VS will create a folder as the project name in the Location.
- Compiling generates some .cs files in the obj folder which will trigger the game's whitelist, preventing your mod from compiling. To avoid this you should not have the project in _Data\\Scripts\\_, you can have it in mod's root folder or somewhere else entirely if you want to set up some post-build copying or something.
- You can simply create the project elsewhere then move the contents to your mod or somewhere else too.

3. ## In the 3rd window just continue

Leave Target Framework to what it is, we'll override it later anyway.

4. ## Set platform to x64

At the top it says `[Debug] [Any CPU]`, from [Any CPU] drop down you can go to Configuration manager:

![](Assets/ConfigurationManager.png)

Then Active Solution Platform's drop down pick \<New...\>, it should pre-select x64 and then just click Ok.

![](Assets/SetPlatform.png)

Ensure project's platform is also using that newly made x64.

5. ## Edit .csproj file

This simplifies a lot of manual configuration with one swoop.

Once project is created and loaded, double-click the project to open the .csproj file for editing.

![](Assets/DoubleClickProject.png)

Note that it will automatically download the latest version of MDK2 mod analyzer through NuGet, if you don't want it you can remove its ItemGroup from the XML.

Then replace its contents with:

(Top-right of the box you can copy all in one click)
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <RootNamespace>YourName.ModName</RootNamespace>
    <TargetFramework>net48</TargetFramework>
    <Platforms>x64</Platforms>
    <LangVersion>6</LangVersion>
    <GenerateAssemblyInfo>false</GenerateAssemblyInfo>
    <GenerateNeutralResourcesLanguageAttribute>false</GenerateNeutralResourcesLanguageAttribute>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Mal.Mdk2.ModAnalyzers" Version="*" />
  </ItemGroup>

  <ItemGroup>
    <Reference Include="netstandard">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\netstandard.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="ProtoBuf.Net.Core">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\ProtoBuf.Net.Core.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Sandbox.Common">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\Sandbox.Common.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Sandbox.Game">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\Sandbox.Game.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Sandbox.Graphics">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\Sandbox.Graphics.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="SpaceEngineers.Game">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\SpaceEngineers.Game.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="SpaceEngineers.ObjectBuilders">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\SpaceEngineers.ObjectBuilders.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage.Game">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.Game.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage.Input">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.Input.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage.Library">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.Library.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage.Math">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.Math.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="VRage.Render">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\VRage.Render.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="System.Collections.Immutable">
      <HintPath>C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\System.Collections.Immutable.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

</Project>
```

Don't save yet, see next step.

7. ## Input SE's install folder

Find-and-replace (Ctrl+H) all the paths from `<HintPath>` to point to your SE install folder.

Also optionally change `<RootNamespace>` as it affects the namespace of newly created classes.

![](Assets/EditCsproj.png)

Now save the .csproj file (Ctrl+S).

8. ## Reload solution

It might ask by itself or might not, but better safe and just reload the solution: File -> Close solution, then pick the solution again in the window that pops up (or File -> Start window if it doesn't pop up).


9. ## (Optional) Test whitelist checker

If you want to test the whitelist checker, type `System.Threading.Thread t;` in a class and see if it complains.

---

And now you can pretty much start programming your mod! You'll need some template classes to get started so follow the link below.

You can also make this project a template so you can speed up future projects creations, in Project -> Export Template.

# Next steps

Go back to the [quick intro guide](Quick-Intro-to-Space-Engineers-Modding#scriptsprogramming-cs-files) to see what to do next in regards to scripting.