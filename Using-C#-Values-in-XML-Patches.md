It is also possible to use vanilla settings in XML patches, if you would prefer not to use XML Extension's settings menu.

First create your mod settings menu like you normally would in C#, there is no difference. Then use the External versions of all the mod setting patches instead. [See here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSettingExternal#example) for an example.

This can be used to access any C# value, not just from Mod Settings, although that is the most common use case.