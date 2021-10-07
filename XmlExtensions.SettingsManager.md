```cs
public static class SettingsManager
{
    public static string GetSetting(string modId, string key);

    public static void SetSetting(string modId, string key, string value);

    public static bool TryGetSetting(string modId, string key, out string value);

    public static string GetDefaultValue(string modId, string key);

    public static void SetDefaultValue(string modId, string key, string value);

    public static bool ContainsKey(string modId, string key);

    public static IEnumerable<string> GetKeys(string modId);
}
```
# Description
`XmlExtensions.SettingsManager` is a static class that contains a few methods to allow you to access and modify the settings that XML Extensions manages.
 
# Methods
* `string GetSetting(string modId, string key)`: Returns the current value of the setting as a string.

* `void SetSetting(string modId, string key, string value)`: Sets the value of the setting to the `value` argument. Creates a new setting if one doesn't yet exist with the given `key`.

* `bool TryGetSetting(string modId, string key, out string value)`: Tries to set `value` to the value of the setting. If the setting with the given key can't be found, it will return false. Otherwise, it will return true.

* `string GetDefaultValue(string modId, string key)`: Returns the defaultValue of the given key.

* `void SetDefaultValue(string modId, string key, string value)`: Sets the defaultValue of the setting to the given value.

* `bool ContainsKey(string modId, string key)`: Returns whether or not a mod has the given key saved.

* `IEnumerable<string> GetKeys(string modId)`: Returns an `IEnumerable` through all keys a given mod uses.

# Example
In this example we are getting a multiplier, which is a float, from our mod's settings.

```cs
using XmlExtensions;
float multiplier = float.Parse(SettingsManager.GetSetting("yourModId", "multiplierKey")); 
```
