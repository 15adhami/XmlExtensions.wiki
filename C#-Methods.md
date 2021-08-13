XML Extensions has a few C# methods to allow you to access and modify mod settings.

* `string XmlExtensions.XmlMod.getSetting(string modId, string key)`: Returns the value of the setting as a string.

* `bool XmlExtensions.XmlMod.tryGetSetting(string modId, string key, out string value)`: Tries to set `value` to the value of the setting as a string. If it failed, such as the setting not existing, then it will return false. Otherwise it will return true.

* `void XmlExtensions.XmlMod.setSetting(string modId, string key, string value)`: Sets the value of the setting to `value`. Creates a setting with the given `key` if it doesn't already exist.