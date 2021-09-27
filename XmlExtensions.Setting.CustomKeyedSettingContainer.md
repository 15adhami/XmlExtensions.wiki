```cs
public abstract class CustomKeyedSettingContainer
{
    public string key;
    public string defaultValue;
    public string label;

    public virtual void Init();

    public virtual bool SetDefaultValue(string modId);

    public virtual float CalculateHeight(float width, string selectedMod);

    public virtual void DoSettingContents(Rect rect, string selectedMod);
}
```
# Description
`XmlExtensions.Setting.CustomKeyedSettingContainer` is an abstract class that allows you to inherit from it to embed C# code in your SettingsMenuDef, and allows you to edit a keyed setting. Your setting will automatically inherit the fields `key`, `defaultValue`, and `label`. It will automatically initialize, and Scribe-save for you.
 
# Methods
* `void Init()`: This method is called exactly one time right after the game finishes loading. You may override this method to run any sort of initialization code; otherwise you may skip this method entirely.

* `bool SetDefaultValue(string modId)`: The method for initializing the defaultValue of the setting. Normally you may ignore this, unless you are trying to create a setting that contains other settings, or allows for multiple keys.

* `float CalculateHeight(float width, string selectedMod)`: This method must be overridden, and must return the height of your setting in pixels. The `width` parameter is the width of the column the setting is contained in, given in pixels. `selectedMod` is the modId of the mod that is currently active in the "More Mod Settings" menu, usually used in methods from `SettingsManager`.

* `void DoSettingContents(Rect rect, string selectedMod)`: This is the code that will be run every frame the setting is being displayed. The `rect` parameter is the `UnityEngine.Rect` object you must draw your setting in, the height of it will be the value returned by your implementation of `CalculateHeight`. 

# Example
Read [Adding C# Code to Settings Menus](https://github.com/15adhami/XmlExtensions/wiki/Adding-C%23-Code-to-Settings-Menus).
