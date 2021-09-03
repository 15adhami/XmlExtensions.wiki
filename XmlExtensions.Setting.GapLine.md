```xml
<Operation Class="XmlExtensions.Setting.GapLine">
    <spacing>default = 24</spacing>
    <thickness>default = 1</thickness>
</Operation>
```
# Description
`XmlExtensions.Setting.GapLine` is a setting that is meant to only be used in SettingsMenuDefs. It simply creates a vertical empty gap, and places a horizontal line through the middle of it.

The extra spacing from 'XmlExtensions.CreateSettings' won't be applied after this setting.

# Parameters
* `int spacing = 24`: The size of the gap in number of pixels.

* `int thickness = 1`: The thickness of the line in number of pixels.

# Example
```xml
<li Class="XmlExtensions.Setting.GapLine"/>
```
![image](https://user-images.githubusercontent.com/35755361/132068898-781940eb-d731-45df-b548-304e405440ab.png)
