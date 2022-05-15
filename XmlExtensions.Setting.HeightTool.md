```xml
<li Class="XmlExtensions.Setting.HeightTool"/>
```
# Description
`XmlExtensions.Setting.HeightTool` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a tool to help you design your settings menu. It will draw a border around the current `UnityEngine.Rect` that it is contained in, and allows you to pick it's height.

Every Setting has another tag `<showDimensions>` that when set to `true`, shows you how large the Setting is. This tag is not displayed in the reference for any Setting to remove redundancy, but it can be applied to any of the settings.

# Example
![image](https://user-images.githubusercontent.com/35755361/136694070-9844fedd-bdcf-4377-ae2d-237fceea840d.png)