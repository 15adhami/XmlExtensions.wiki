```xml
<li Class="XmlExtensions.Action.ResetSettings">
    <keys>default = null</keys>
    <values>default = null</values>
</li>
```
# Description
`XmlExtensions.Action.ResetSettings` is an action that resets the settings of your mod back to default. You may choose to reset specific settings, or all of them. You may also choose to set keys to a given value.

# Parameters
* `List<string> keys = null`: The list of settings that will be reset to default when this button is pressed. If this is null, then it will reset every setting.

* `List<string> values = null`: If provided, then the provided keys will be set to the provided settings. The number of provided keys must match the number of provided values.

# Example
Adding a button which resets all settings when pressed:
```xml
<li Class="XmlExtensions.Setting.Button">
    <label>Reset Settings</label>
    <actions>
        <li Class="XmlExtensions.Action.ResetSettings"/>
    </actions>
</li>
```

# Example
Adding a button which sets a few settings to specific values when pressed:
```xml
<li Class="XmlExtensions.Setting.Button">
    <label>Preset 1</label>
    <actions>
        <li Class="XmlExtensions.Action.ResetSettings">
            <keys>
                <li>key1</li>
                <li>key2</li>
            </keys>
            <values>
                <li>value1</li>
                <li>value1</li>
            </values>
        </li>
    </actions>
</li>
```