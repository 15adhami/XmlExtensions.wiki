```xml
<li Class="XmlExtensions.Setting.DrawImage">
    <texPath></texPath>
    <scale>default = null</scale>
    <dimensions>default = null</dimensions>
    <anchor>default = Middle</anchor>
    <actions>
        default = null
    </actions>
</li>
```
# Description
`XmlExtensions.Setting.DrawImage` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It simply draws the image that the texPath is pointing to. You may optionally scale it, give it a fixed size in pixels, or position it. The image will automatically be adjusted to fit in the settings window if it is too large.

# Parameters
* `string texPath`: The path to the image file.

* `float scale = null`: If provided, will multiply the height and width by this value. Cannot be used along with `dimensions`.

* `Vector2 dimensions = null`: If provided, will forcibly draw the image with these set dimensions. Cannot be used along with `scale`. For example, setting this to (16,16) will draw the image 16px by 16px.

* `string anchor = Middle`: Can be `Left`, `Right`, or `Middle`. Defines where the image will be drawn.

* `List<ActionContainer> actions = null`: When the image is clicked, the provided actions will be run.

# Example
1. This example draws the peace talks quest icon to the settings window.
```xml
<li Class="XmlExtensions.Setting.DrawImage">
    <texPath>World/WorldObjects/Expanding/PeaceTalks</texPath>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132068688-44229107-58e1-4f13-8174-ebf40a6e420f.png)