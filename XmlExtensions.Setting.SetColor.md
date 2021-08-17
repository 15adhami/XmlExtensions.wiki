```xml
<Operation Class="XmlExtensions.Setting.SetColor">
    <color>default = (255,255,255)</color>
</Operation>
```
# Description
`XmlExtensions.Setting.SetColor` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It sets the GUI color of every setting following this one to the specified color.

# Parameters
* `Color color = (255,255,255)`: The color that the settings will be. 

# Example

Read "How to Create Mod Settings"