XML Extensions has a few C# methods to allow you to access and save mod settings.

* `string XmlExtensions.SettingsManager.GetSetting(string modId, string key)`: Returns the value of the setting as a string.

* `bool XmlExtensions.SettingsManager.TryGetSetting(string modId, string key, out string value)`: Tries to set `value` to the value of the setting as a string. If it failed, such as the setting not existing, then it will return false. Otherwise it will return true.
<!---
* ` void XmlExtensions.SettingsManager.SetSetting(string modId, string key, string value)`: This method sets the key to the value. Set `value` to the output of any setting: checkbox, slider, etc. It does NOT save it using scribe, it will only save it temporarily while the game is running. Use `ScribeLook()` to save it permanently. Note: must be saved as a string.

* `void XmlExtensions.SettingsManager.ScribeLook()`: This saves all the changes using the Scribe.-->

# Example
In this example we are getting a multiplier, which is a float, from our mod's settings.

```cs
using XmlExtensions;
float multiplier = float.Parse(SettingsManager.GetSetting("yourModId", "multiplierKey")); 
```