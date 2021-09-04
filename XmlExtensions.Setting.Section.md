```xml
<Operation Class="XmlExtensions.Setting.Section">
    <height>default = -1</height>
    <padding>default = 4</padding>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</Operation>
```
# Description
`XmlExtensions.Setting.Section` is a setting that is meant to only be used in SettingsMenuDefs. It creates a grey-backgrounded box around the settings in the list.

# Parameters
* `int height = -1`: If provided, this is the height of the section. If this is negative, then the box will automatically fit to the size of the list of settings.

* `int padding = 4`: The number of pixels of padding for the settings inside of the section.

* `List<SettingContainer> settings`: The list of settings inside the section.

# Example