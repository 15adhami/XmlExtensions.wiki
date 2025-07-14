```xml
<li Class="XmlExtensions.Action.ResetSettings">
    <keys>default = null</keys>
    <values>default = null</values>
</li>
```
# Description
`XmlExtensions.Action.ResetSettings` is an action that resets the settings of your mod back to default. You may choose to reset specific settings, or all of them. You may also choose to set keys to a given value.

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `List<string> keys = null`: The list of settings that will be reset to default when this button is pressed. If this is null, then it will reset every setting.

* `List<string> values = null`: If provided, then the provided keys will be set to the provided settings. The number of provided keys must match the number of provided values.
