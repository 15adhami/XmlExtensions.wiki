XML Extensions includes many pre-built settings for you to call in XML. However, there may be things that you want to do that XML Extensions doesn't natively support. In these cases, you may write the settings in C#, then reference it in the XML to embed it in your menu.

The process for this is to create a new class that inherits from `SettingContainer`. Then you must implement the methods `CalculateHeight` and `DrawSettingContents`. In the method `CalculateHeight`, you are given the width of the current column the setting is placed in, and the modId of the currently active mod in the settings menu. This method returns the height of your setting, in pixels. In the method `DrawSettingContents`, you are given a `UnityEngine.Rect` whose height is equal to the value returned by `CalculateHeight`, and the modId of the currently selected mod. You must implement the code that displays the setting in this method.

The class `SettingsManager` contains useful methods for writing custom settings. Read the C# reference to see everything you can do.

If you are having trouble writing custom settings, join the XML Extensions discord for help.

# Basic Example

Let's look at an example of simply printing some text to the screen:

```cs
using XmlExtensions;
using XmlExtensions.Setting;

public class ExampleText : SettingContainer
{
    // All parameters will appear as a node you can define in the XML
    public string text;

    // Calculate height of the text with Small GameFont
    public override float CalculateHeight(float width, string selectedMod)
    {
        GameFont currFont = Verse.Text.Font;
        Verse.Text.Font = GameFont.Small;
        float h = (float)Math.Ceiling(Verse.Text.CalcHeight(text, width));
        Verse.Text.Font = currFont;
        // Adding some spacing so it looks nicer when the settings are stacked on top of each other
        return h + SettingsManager.GetDefaultSpacing();
    }

    public override void DrawSettingContents(Rect rect, string selectedMod)
    {
        GameFont currFont = Verse.Text.Font;
        Verse.Text.Font = GameFont.Small;
        Widgets.Label(rect, text);          
        Verse.Text.Font = currFont;
    }        
}
```
Now in order to add this setting to your menu, simply add this node to the SettingsMenuDef of your mod:
```xml
<li Class="YourNamespace.ExampleText">
    <text>Text here</text>
</li>
```

# Keyed Settings
You may access and edit the keyed values that XML Extensions creates as well. To do this, inherit from `KeyedSettingContainer` instead. Your class will automatically inherit the XML nodes `<label>`, `<key>`, and `<defaultValue>`. In addition, initializing the default setting and saving the value with Scribe is done for you automatically; you just need to implement the same methods as before. Use methods from `SettingsManager` to access the settings that XML Extensions manages. Here is an example of creating a checkbox setting:

```cs
using XmlExtensions;
using XmlExtensions.Setting;

public class ExampleCheckbox : KeyedSettingContainer
{
    public override float CalculateHeight(float width, string selectedMod)
    {
        // The height of a checkbox is 22px
        return 22 + SettingsManager.GetDefaultSpacing();
    }

    public override void DrawSettingContents(Rect rect, string selectedMod)
    {
        bool b = bool.Parse(SettingsManager.GetSetting(selectedMod, key));
        Widgets.CheckboxLabeled(rect, label, ref b);
        SettingsManager.SetSetting(selectedMod, key, b.ToString());
    }        
}
```

# Settings That Contain Other Settings
Many settings, such as `Setting.SplitColumn` and `Setting.ToggleableSettings`, have the ability to hold and display other settings. You may implement this ability yourself. The process for doing this is a little more work, as you need to make sure you override the `SetDefaultValue()`, `Init()`, and `PreClose()` methods as well. However, your class will inherit many useful methods that will automate most of the process for you. This is a copy/paste of the implementation of `Setting.ToggleableSettings`:
```cs
public class ToggleableSettings : SettingContainer
{
    public string key;
    public List<SettingContainer> caseTrue;
    public List<SettingContainer> caseFalse;

    protected override bool SetDefaultValue(string modId)
    {
        if (!SetDefaultValueSettingsList(modId, caseTrue, "caseTrue"))
        {
            return false;
        }
        if (!SetDefaultValueSettingsList(modId, caseFalse, "caseFalse"))
        {
            return false;
        }
        return true;
    }

    protected override bool Init()
    {
        if (!InitializeSettingsList(caseTrue, "caseTrue"))
        {
            return false;
        }
        if (!InitializeSettingsList(caseFalse, "caseFalse"))
        {
            return false;
        }
        return true;
    }

    protected override float CalculateHeight(float width, string selectedMod)
    {
        return bool.Parse(SettingsManager.GetSetting(selectedMod, key)) ? GetHeightSettingsList(width, selectedMod, caseTrue) : GetHeightSettingsList(width, selectedMod, caseFalse);
    }

    protected override void DrawSettingContents(Rect inRect, string selectedMod)
    {
        List<SettingContainer> settings;
        if (bool.Parse(SettingsManager.GetSetting(selectedMod, key)))
        {
            settings = caseTrue;
        }
        else
        {
            settings = caseFalse;
        }
        if (settings != null)
        {
            DrawSettingsList(inRect, selectedMod, settings);
        }
    }

    protected override bool PreClose(string selectedMod)
    {
        if (!DoPreCloseSettingsList(selectedMod, caseTrue, "caseTrue"))
        {
            return false;
        }
        if (!DoPreCloseSettingsList(selectedMod, caseFalse, "caseFalse"))
        {
            return false;
        }
        return true;
    }
}
```
The `SetDefaultValue()` method is run immediately after the game finishes booting, it sets the default value of the settings. After that, the `Init()` method is run, it is usually used to do any precomputation or run any initialization code. When a user closes a settings menu for a mod, all the `PreClose()` methods for the settings that mod uses will be run. You can update the DefDatabase or do anything else at this time.

It is recommended you read through the source of XML Extensions to see how the settings are implemented if you need more examples. The files for settings are located in `Source/XmlObjects/Setting/Settings`.