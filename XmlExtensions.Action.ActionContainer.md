```cs
public abstract class ActionContainer
{
    // Add any fields that you would like    

    protected virtual bool Init(); <!-- Optional -->

    protected virtual bool ApplyAction();
}
```
# Description
`XmlExtensions.Action.ActionContainer` is a class that you may inherit from in order to add C# actions to your menu, or to run C# during the patching phase. You may override the `ApplyAction()` method and run any code you would like. The `Init()` method will be run exactly once, after XML patching.

You can add as many fields as you want, which you may then give values in the XML. This allows you to create input parameters for yourself.

# Example

We can run any custom C# code we want when the user closes/opens the menu by doing the following:
```cs
using XmlExtensions.Action;

public class ExampleAction : ActionContainer
{
    // You may define a custom field here and use it in your menu

    protected override bool ApplyAction()
    {
        Verse.Log.Message("Example Text");
        // Any code you want
    }
}
```

Now in our SettingsMenuDef, it should look like this:
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        ...
    </settings>
    <postCloseActions>
        <li Class="YourNamespace.ExampleAction"/>
    </postCloseActions>
</XmlExtensions.SettingsMenuDef>
```