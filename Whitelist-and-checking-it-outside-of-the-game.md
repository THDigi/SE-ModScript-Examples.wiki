***

Moved to SE Wiki: https://spaceengineers.wiki.gg/wiki/Modding/Reference/ModScripting

***

<details>
<summary>Old contents</summary>

## What is the whitelist

The mod scripts obey a whitelist of types (and in some cases specific methods in types) so that they cannot access things outside of the game context or mess around with too many game internals. This list is pretty complicated.

Official API docs site: [keensoftwarehouse.github.io](https://keensoftwarehouse.github.io/SpaceEngineersModAPI/api/index.html)  
However this list is **incomplete** even in terms of SE's own objects, for example `MyGunBase` does not show up there.  
It also does not include whitelisted .NET/C# things which there are plenty, like `System.Math` or `System.IO.Path`.

The actual whitelist patterns from the game: [Whitelist Overview](Whitelist-Overview) (there's one for [PB API on MDK wiki](https://github.com/malware-dev/MDK-SE/wiki/Whitelist-Overview) too).

<details>
<summary>If you wish to look at it using a decompiler then it's added to in 3 places:</summary>

- `MyScriptWhitelist.ctor()`
- `MySpaceGameCustomInitialization.InitIlChecker()`
- `MySandboxGame.InitIlChecker()`

</details>

## Checking whitelist automatically

Analyzers for IDEs can be used to automatically check the current code for whitelist to let you know in realtime if a type/method/prop/etc is prohibited.

There's currently 2 analyzers which can be used in probably any IDE:

- MDK2 Analyzer  
The [VS setup guide](Visual-Studio-Setup) already includes this analyzer.  
To add this to existing or older projects, rightclick project -> Manage NuGet packages then search for `Mal.Mdk2.ModAnalyzers` and install it, done!

- [SE Whitelist Diagnostic](https://github.com/WhitePhoera/SEWhitelistDiagnostic#readme)  
No longer maintained.
</details>