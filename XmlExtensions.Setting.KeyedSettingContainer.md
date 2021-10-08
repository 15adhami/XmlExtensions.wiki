```cs
public abstract class KeyedSettingContainer
{
    public string key;
    public string label;
    public string defaultValue;

    protected virtual bool SetDefaultValue(string selectedMod);

    protected virtual bool Init(string selectedMod);

    protected virtual float CalculateHeight(float width, string selectedMod);

    protected abstract void DrawSettingContents(Rect rect, string selectedMod);

    protected virtual bool PreClose(string selectedMod);
}
```
# Description
`XmlExtensions.Setting.KeyedSettingContainer` is an abstract class that allows you to inherit from it to embed C# code in your SettingsMenuDef. It is identical to `SettingContainer`, but automates the use of one key in your setting. Your class will automatically inherit the tags `<key>`, `<label>`, and `defaultValue`. If you only want to edit one key with your setting, such as `Checkbox` or `Textbox`, then you only need to override `CalculateHeight` and `DrawSettingContents`.
 
# Methods To Override
* `bool SetDefaultValue(string selectedMod)`: The method for initializing the defaultValue of the setting, it runs one time before all the other methods, right after the game finishes booting. If you only want to edit one key, do not override this setting as it will be done for you automatically. Alternatively, you may call `base.SetDefaultValue(modId)`, and override this with any extra code, or just override it completely (see the implementation of `Setting.Range` for an example).

* `bool Init(string selectedMod)`: This method is called exactly one time right after `SetDefaultValue()`. You may override this method to run any sort of initialization code; otherwise you may skip this method entirely (see the implementation of `Setting.DrawImage` for an example). If your setting contains other settings, remember to initialize those settings as well. Return `false` if there is an error.

* `float CalculateHeight(float width, string selectedMod)`: This method returns the height of your setting for the current frame, in pixels. The `width` parameter is the width of the column the setting is contained in, given in pixels. `selectedMod` is the modId of the mod that is currently active in the "More Mod Settings" menu.

* `void DrawSettingContents(Rect rect, string selectedMod)`: This is the code that will be run every frame the setting is being displayed. The `rect` parameter is the `UnityEngine.Rect` object you must draw your setting in, the height of it will be the value returned by your implementation of `CalculateHeight`.

* `bool PreClose(string selectedMod)`: This method will be called when the user closes a mod menu that contains your setting. For example, you could use this method to update the DefDatabase with the new settings values, so the user won't have to restart the game to see the changes. If your setting contains other settings, remember to call `PreClose()` on those settings as well. Return `false` if there was an error.

# Helper Methods
In order to help you create your settings, your class will inherit some useful methods that you may use to automatically do some things. Alternatively, you may manually initialize settings and skip these methods.

* `int GetDefaultSpacing()`: Returns the default spacing of the active menu.

* `void SetActiveMenu(string defName)`: Sets the active menu to the one given by the defName provided.

* `bool SetDefaultValueSettingsList(string modId, List<SettingContainer> settings)`: Iterates through the list of settings and sets their default values. Will automatically handle error reporting for you as well. Returns false if any of them failed.

* `bool SetDefaultValueSettingsList(string modId, List<SettingContainer> settings, string name)`: Iterates through the list of settings and sets their default values. Will automatically handle error reporting for you as well, the `name` parameter will be used in error reporting if there was a failure. Returns false if any of them failed. Use this one over the previous one if your setting requires more than one list of settings, such as `Setting.SplitColumn`.

* `bool InitializeSettingsList(List<SettingContainer> settings)`: Iterates through the list of settings and initializes the settings. Will automatically handle error reporting for you as well. Returns false if any of them failed.

* `bool InitializeSettingsList(List<SettingContainer> settings, string name)`: Iterates through the list of settings and initializes the settings. Will automatically handle error reporting for you as well, the `name` parameter will be used in error reporting if there was a failure. Returns false if any of them failed. Use this one over the previous one if your setting requires more than one list of settings, such as `Setting.SplitColumn`.

* `float GetHeightSettingsList(float width, string selectedMod, List<SettingContainer> settings)`: Calculates the the total height of a list of settings.

* `void DrawSettingsList(Rect rect, string selectedMod, List<SettingContainer> settings)`: Draws a list of settings. The height of the `UnityEngine.Rect` must be the height of the list of settings.

* `bool DoPreCloseSettingsList(string modId, List<SettingContainer> settings)`: Iterates through the list of settings and runs the `PreClose()` method for each setting. Will automatically handle error reporting for you as well. Returns false if any of them failed.

* `bool DoPreCloseSettingsList(string modId, List<SettingContainer> settings, string name)`: Iterates through the list of settings and runs the `PreClose()` method for each setting. Will automatically handle error reporting for you as well, the `name` parameter will be used in error reporting if there was a failure. Returns false if any of them failed. Use this one over the previous one if your setting requires more than one list of settings, such as `Setting.SplitColumn`.

# Example
Read [Adding C# Code to Settings Menus](https://github.com/15adhami/XmlExtensions/wiki/Adding-C%23-Code-to-Settings-Menus).
