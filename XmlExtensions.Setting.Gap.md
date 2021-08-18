```xml
<Operation Class="XmlExtensions.Setting.Gap">
    <spacing>default = 24</spacing>
</Operation>
```
# Description
`XmlExtensions.Setting.Gap` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It simply creates a vertical empty gap, counted in number of pixels.

The extra spacing from 'XmlExtensions.CreateSettings' won't be applied after this setting.

# Parameters
* `int spacing = 24`: The size of the gap in number of pixels.

# Example

Read "How to Create Mod Settings"
