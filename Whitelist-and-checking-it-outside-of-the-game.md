The mod scripts obey a whitelist of types (and in some cases specific methods in types) so that they cannot access things outside of the game context or mess around with too many game internals...

The list is pretty complicated: [from SEWhitelistDiagnostic's source](https://github.com/WhitePhoera/SEWhitelistDiagnostic/blob/master/SEWhitelistChecker/SEWhitelistChecker/ModData.cs)

There's an analyzer for Visual Studio 2017/2019: https://github.com/WhitePhoera/SEWhitelistDiagnostic - usage explained there.

~~Or you can use PhoBot in the Keen discord with **?wcheck TypeNameHere**. It's only for types, do not ask it to check methods/fields/etc. You can also private-message **PhoBot#4124** with the command to not spam the public chat.~~

Bot has been offline for several months now.