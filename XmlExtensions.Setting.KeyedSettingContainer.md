```cs
public abstract class KeyedSettingContainer
{
    public string key;
    public string label;
    public string defaultValue;

    protected virtual bool SetDefaultValue(string modId);

    protected virtual bool Init();

    protected virtual float CalculateHeight(float width, string selectedMod);

    protected abstract void DrawSettingContents(Rect rect, string selectedMod);

    protected virtual bool PreClose(string selectedMod);
}
```
# Description
`XmlExtensions.Setting.KeyedSettingContainer` is an abstract class that allows you to inherit from it to embed C# code in your SettingsMenuDef. It is identical to `SettingContainer`, but automates the use of one key in your setting. Your class will automatically inherit the tags `<key>`, `<label>`, and `defaultValue`. If you only want to edit one key with your setting, such as `Checkbox` or `Textbox`, then you only need to override `CalculateHeight` and `DrawSettingContents`.
 
# Methods
* `bool SetDefaultValue(string modId)`: The method for initializing the defaultValue of the setting, it runs one time before all the other methods, right after the game finishes booting. If you only want to edit one key, do not override this setting. Alternatively, you may call `base.SetDefaultValue(modId)`.

* `bool Init()`: This method is called exactly one time right after `SetDefaultValue()`. You may override this method to run any sort of initialization code; otherwise you may skip this method entirely (see the implementation of `Setting.DrawImage` for an example). Return `false` if there is an error.

* `float CalculateHeight(float width, string selectedMod)`: This method returns the height of your setting for the current frame, in pixels. The `width` parameter is the width of the column the setting is contained in, given in pixels. `selectedMod` is the modId of the mod that is currently active in the "More Mod Settings" menu.

* `void DrawSettingContents(Rect rect, string selectedMod)`: This is the code that will be run every frame the setting is being displayed. The `rect` parameter is the `UnityEngine.Rect` object you must draw your setting in, the height of it will be the value returned by your implementation of `CalculateHeight`.

* `bool PreClose(string selectedMod)`: This method will be called when the user closes a mod menu that contains your setting. For example, you could use this method to update the DefDatabase with the new settings values, so the user won't have to restart the game to see the changes. Return `false` if there was an error.

# Example
Read [Adding C# Code to Settings Menus](https://github.com/15adhami/XmlExtensions/wiki/Adding-C%23-Code-to-Settings-Menus).
