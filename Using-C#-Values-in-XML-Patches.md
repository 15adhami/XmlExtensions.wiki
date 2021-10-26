It is also possible to use vanilla settings in XML patches, if you would prefer not to use XML Extension's settings menu.

First create your mod settings menu like you normally would in C#, there is no difference. Then use the External versions of all the mod setting patches instead. [See here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSettingExternal#example) for an example.

If you want to run arbitrary C# code at patching, it's recommended to write your own patch operation. (XML Extensions will still improve error reporting for it)