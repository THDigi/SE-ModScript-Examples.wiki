The mod scripts obey a whitelist of types (and in some cases specific methods in types) so that they cannot access things outside of the game context or mess around with too many game internals...

The list is pretty complicated: [from SEWhitelistDiagnostic's source](https://github.com/WhitePhoera/SEWhitelistDiagnostic/blob/master/SEWhitelistChecker/SEWhitelistChecker/ModData.cs)

There's an analyzer for Visual Studio 2017/2019: https://github.com/WhitePhoera/SEWhitelistDiagnostic - usage explained there, download from its [Releases](https://github.com/WhitePhoera/SEWhitelistDiagnostic/releases) page.

---

A reminder, dlls you get from online sources are blocked by Windows, you can unblock them in rightclick -> Properties and check `Unblock`:

![Image of rightclick properties on a blocked file](https://i.imgur.com/Xen5GmU.png)

---

Important: As somewhat mentioned by step 4 in the analyzer's github, you need to set the error level, otherwise it won't show anything.
Configure it like so, you can pick whatever level you wish, I would recommend `Warning` to be less invasive when the analyzer inevitably gets out of date again =)

![](https://i.imgur.com/YjRrnX3.png)