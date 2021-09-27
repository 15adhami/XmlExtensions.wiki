```cs
public static class SettingsManager
{
    public static int GetDefaultSpacing();

    public static string GetSetting(string modId, string key);

    public static void SetSetting(string modId, string key, string value);

    public static bool TryGetSetting(string modId, string key, out string value);
}
```
# Description
`XmlExtensions.SettingsManager` is a static class that contains a few methods to allow you to access and modify the settings that XML Extensions manages.
 
# Methods
* `int GetDefaultSpacing()`: Returns the spacing of the currently active SettingsMenuDef.

* `string GetSetting(string modId, string key)`: Returns the value of the setting as a string.

* `void SetSetting(string modId, string key, string value)`: Sets the value of the setting to the `value` argument. Creates a new setting if one doesn't yet exist with the given `key`.

* `bool TryGetSetting(string modId, string key, out string value)`: Tries to set `value` to the value of the setting. If the setting with the given key can't be found, it will return false. Otherwise, it will return true.

# Example
Read "Custom Patches Using PatchDefs"

See [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch#example) for a mod that makes good use of PatchDefs.
