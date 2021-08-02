```xml
<Operation Class="XmlExtensions.Setting.Gap">
    <spacing>default = -1</spacing>
</Operation>
```
# Description
`XmlExtensions.Setting.Gap` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It simply skips lines in the mod settings window, counted in number of pixels.

# Parameters
* `int spacing`: The size of the gap in number of pixels. If negative, will use the default value given by `XmlExtensions.CreateSettings`.

# Example


