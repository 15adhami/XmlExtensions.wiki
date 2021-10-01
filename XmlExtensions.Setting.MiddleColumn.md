```xml
<Operation Class="XmlExtensions.Setting.MiddleColumn">
    <split>default = 0.5</split>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </settings>
</Operation>
```
# Description
`XmlExtensions.Setting.MiddleColumn` is a setting that is meant to only be used in SettingsMenuDefs. It creates a column in the middle of the current rectangle.

Useful if you are trying to create a simple settings menu, and don't need all the extra space.

# Parameters
* `float split = 0.5`: The fraction of the total width that the column will occupy.

* `List<SettingContainer> settings`: The list of settings that will appear in the column.

# Example