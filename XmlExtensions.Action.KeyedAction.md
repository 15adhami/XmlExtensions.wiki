```cs
public abstract class KeyedAction
{
    public string key;
    // Add any other fields that you would like    

    protected virtual bool ApplyKeyedAction(string oldValue, string newValue);
}
```
# Description
`XmlExtensions.Action.KeyedAction` is a class that you may override in order to add C# actions to your menu. When the given key is saved, the method `ApplyKeyedAction` will be called, and you will be given the old and new value (potentially the same). You may run any code here, such as updating the DefDatabase, etc.

You can add as many fields as you want, which you may then give values in the XML. This allows you to create input parameters for yourself.

# Example
Assume we simply have a slider in our menu, and every time the key associated with it gets saved, we want to print the value of it. For the sake of example, we will also print some extra text defined in the XML.
```cs
using XmlExtensions.Action;

public class ExampleAction : KeyedAction
{
    public string text;

    protected override bool ApplyKeyedAction(string oldValue, string newValue)
    {
        Verse.Log.Message("This is the text: " + text);
        Verse.Log.Message("This is the new value of the key: " + newValue);
    }
}
```

Now in our SettingsMenuDef, it should look like this:
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.Slider">
            <key>exampleKey</key>
            <defaultValue>2</defaultValue>
            <min>0</min>
            <max>4</max>
        </li>
    </settings>
    <keyedActions>
        <li Class="YourNamespace.ExampleAction">
            <key>exampleKey</key>
            <text>banana</text>
        </li>
    </keyedActions>
</XmlExtensions.SettingsMenuDef>
```

What this does, is that every time the key "exampleKey" is saved (usually when your settings menu is closed), the method we defined will be called with the value for `<text>` that we gave. So it will print "This is the text: banana" and on the next line, "This is the new value of the key: {value}" where {value} is whatever value the key is.