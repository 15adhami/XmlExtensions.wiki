```xml
<li Class="XmlExtensions.Setting.SetColor">
    <color>default = (255,255,255)</color>
    <key>default = null</key>
</li>
```
# Description
`XmlExtensions.Setting.SetColor` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It sets the GUI color of every setting following this one to the specified color.

# Parameters
* `Color color = (255,255,255)`: The color that the settings will be. 

* `string key = null`: If provided, then the color will be taken from the key's value, and updates in real-time. The key must store a color.

# Example
1. In this example, we will set the color of settings to red, then set the color back to white for the rest of the settings:
```xml
<li Class="XmlExtensions.Setting.SetColor">
    <color>(255,0,0)</color>
</li>
<!-- Settings here -->
<li Class="XmlExtensions.Setting.SetColor"/>
<!--More settings here-->
```
2. See [here](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#another-example) for an example with a picture.