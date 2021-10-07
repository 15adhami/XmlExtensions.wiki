NOTE: THIS SYSTEM IS CURRENTLY BEING REFACTORED AND IMPROVED

XML Extensions includes many pre-built settings for you to call in XML. However, there may be things that you want to do that XML Extensions doesn't natively support. In these cases, you may write the settings in C#, then reference it in the XML to embed it in your menu.

The process for this is to create a new class that inherits from `CustomSettingContainer`. Then you must implement the methods `CalculateHeight` and `DoSettingContents`. In the method `CalculateHeight`, you are given the width of the current column the setting is placed in, and the modId of the currently active mod in the settings menu. This method returns the height of your setting, in pixels. In the method `DoSettingContents`, you are given a `UnityEngine.Rect` whose height is equal to the value returned by `CalculateHeight`, and the modId of the currently selected mod. You must implement the code that displays the setting in this method.

The class `SettingsManager` contains useful methods for writing custom settings.

If you are having trouble writing custom settings, join the XML Extensions discord for help.

# Basic Example

Let's look at an example of simply printing some text to the screen:

```cs
using XmlExtensions;
using XmlExtensions.Setting;

public class ExampleText : CustomSettingContainer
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

    public override void DoSettingContents(Rect rect, string selectedMod)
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
You may access and edit the keyed values that XML Extensions creates as well. To do this, inherit from `CustomKeyedSettingContainer` instead. Your class will automatically inherit the XML nodes `<label>`, `<key>`, and `<defaultValue>`. In addition, initializing the default setting and saving the value with Scribe is done for you automatically; you just need to implement the same methods as before. Use methods from `SettingsManager` to access the settings that XML Extensions manages. Here is an example of creating a checkbox setting:

```cs
using XmlExtensions;
using XmlExtensions.Setting;

public class ExampleCheckbox : CustomKeyedSettingContainer
{
    public override float CalculateHeight(float width, string selectedMod)
    {
        // The height of a checkbox is 22px
        return 22 + SettingsManager.GetDefaultSpacing();
    }

    public override void DoSettingContents(Rect rect, string selectedMod)
    {
        bool b = bool.Parse(SettingsManager.GetSetting(selectedMod, key));
        Widgets.CheckboxLabeled(rect, label, ref b);
        SettingsManager.SetSetting(selectedMod, key, b.ToString());
    }        
}
```
<!---
# Settings That Contain Other Settings
Many settings, such as `Setting.SplitColumn` and `Setting.ToggleableSettings`, have the ability to hold and display other settings. You may implement this ability yourself. The base parent class of all settings is `SettingContainer`, and the method that needs to be called is `DrawSetting(Listing_Standard listing, string modId)`. The reason it uses a Listing_Standard instead of a `Rect` is because it makes it easy to draw a list of settings. Also, you need to make sure you override the `Init()` and `SetDefaultValue()` methods appropriately. Here is an example of how to implement `Setting.ToggleableSettings`:
```cs
using XmlExtensions;
using XmlExtensions.Setting;

public class CustomToggleableSettings : CustomSettingContainer
{
    public List<SettingContainer> caseTrue;
    public List<SettingContainer> caseFalse;
    public string key;

    public override void Init()
    {
        if (caseTrue != null)
        {
            foreach (SettingContainer setting in caseTrue)
            {
                setting.Init();
            }
        }
        if (caseFalse != null)
        {
            foreach (SettingContainer setting in caseFalse)
            {
                setting.Init();
            }
        }
    }

    public override void DoSettingContents(Rect rect, string selectedMod)
    {
        if (bool.Parse(SettingsManager.GetSetting(selectedMod, key)))
        {            ​
            ​if (caseTrue != null)
            {
                Listing_Standard listing = new Listing_Standard();
                listing.Begin(rect);
                listing.verticalSpacing = SettingsManager.GetDefaultSpacing();
                ​foreach (SettingContainer setting in caseTrue)
               ​ {
                    ​setting.DrawSetting(listing, selectedMod);
                ​}
                listing.End();
            }
        ​}
        else
        {            ​
            ​if (caseFalse != null)
            {
                Listing_Standard listing = new Listing_Standard();
                listing.Begin(rect);
                listing.verticalSpacing = SettingsManager.GetDefaultSpacing();
                ​foreach (SettingContainer setting in caseFalse)
               ​ {
                    ​setting.DrawSetting(listing, selectedMod);
                ​}
                listing.End();
            }
        ​}
    ​}
}
```
The reason why we aren't inheriting from CustomKeyedSettingContainer is because we don't want to use edit the value of the key, just access it-->