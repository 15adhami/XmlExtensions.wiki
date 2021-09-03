```xml
<Operation Class="XmlExtensions.Setting.Gap">
    <spacing>default = 24</spacing>
</Operation>
```
# Description
`XmlExtensions.Setting.Gap` is a setting that is meant to only be used in SettingsMenuDefs. It simply creates a vertical empty gap, counted in number of pixels.

The extra spacing from 'XmlExtensions.CreateSettings' won't be applied after this setting.

# Parameters
* `int spacing = 24`: The size of the gap in number of pixels.

# Example
```xml
<li Class="XmlExtensions.Setting.Gap"/>
```
![image](https://user-images.githubusercontent.com/35755361/132068820-c7f4a9ce-eec8-4ea1-8125-de97a4c291a6.png)
