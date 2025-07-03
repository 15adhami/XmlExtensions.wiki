```xml
<li Class="XmlExtensions.Setting.ApplyActions">
    <label></label>
    <actions>
        <li Class="Namespace.ActionName">
        </li>
    </actions>
</li>
```
# Description
`XmlExtensions.Setting.ApplyActions` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a button that applies the actions provided when pressed. You can use this together with `Action.ApplyOperations` to make a button that applies patch operations mid-game when it is pressed, use [XmlExtensions.Action.SetSetting](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.SetSetting) to set a setting to a specific value, or create a custom [Action](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.ActionContainer) in C# to run any code.

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `string label`: The text that appears on the button.

* `List<MenuAction> actions`: The list of actions that will be applied.

