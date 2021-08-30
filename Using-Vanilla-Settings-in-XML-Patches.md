It is also possible to use vanilla settings in XML patches, if you would prefer not to use XML Extension's settings menu.

First create your mod settings menu like you normally would in C#, there is no difference. Then use the External versions of all the mod setting patches instead. [See here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSettingExternal#example) for an example.

<!---
You just need to use `XmlExtensions.UseSetting` or `XmlExtensions.OptionalPatch` as you normally would, but don't use `XmlExtensions.CreateSettings`. Here is an example of how it should look like:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>yourModId</modId>
    <key>keyHere</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseTrue>
</Operation>
```
Now to tell XML Extensions what value to use, you must use the following two C# methods:
1. `XmlExtensions.SettingsManager.SetSetting(string modId, string key, string value)`: This method sets the key to the value. It does NOT save it using scribe, it will only save it temporarily while the game is running. Set `value` to the output of any setting: checkbox, slider, etc. Note: must be saved as a string.
2. `XmlExtensions.SettingsManager.ScribeLook()`: This saves all the changes using Scribe. You should call this method exactly one time inside your `ExposeData()` method in your setting menu. If you do not call this, then the next time the user restarts their game the changes you made won't be saved.
-->