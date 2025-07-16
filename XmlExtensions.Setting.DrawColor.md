```xml
<li Class="XmlExtensions.Setting.DrawColor">
    <color>default = (255, 255, 255)</color>
    <key>default = null</key>
    <colorSize>default = 22</colorSize>
    <border>default = 2</border>
    <anchor>default = Middle</anchor>
    <tooltip>default = null</tooltip>
    <actions>
        default = null
    </actions>
</li>
```
# Description
`XmlExtensions.Setting.DrawColor` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It draws a square of the given color.

# Parameters
* `Color color = (255, 255, 255)`: The color of the square.

* `string key = null`: If this is provided, then the color of the square will be the value of the key.

* `float colorSize = 22`: The size of the square.

* `float border = 2`: The size of the border of the square.

* `Anchor anchor = Middle`: The position to anchor the square. Can be `Left`, `Middle`, or `Right`.

* `string tooltip = null`: The tooltip that will be displayed if the mouse is hovered over the square.

* `List<ActionContainer> actions = null`: When the image is clicked, the provided actions will be run.

# Example
Creating a color selection panel, the DrawColor is the colored square at the bottom of the left column: (you can also add an `Action.DisplayWindow` so clicking the `DrawColor` opens a popup window with a color selection panel for that particular color, this can be copied repeatedly to get an entire custom palette from the user)
![image](https://github.com/user-attachments/assets/a0f1a40a-504b-4eff-bf62-c2503a84de0c)

The code:
```xml
<li Class="XmlExtensions.Setting.SplitColumns">
    <gapSize>24</gapSize>
    <drawLine>true</drawLine>
    <widths>
        <li>75</li>
        <li>160</li>
    </widths>
    <anchors>
        <li>Middle</li>
        <li>Middle</li>
        <li>Middle</li>
    </anchors>
    <settings>
        <li>
            <li Class="XmlExtensions.Setting.ColorEntry">
                <key>colorKey</key>
                <defaultValue>(255,255,255)</defaultValue>
            </li>
            <li Class="XmlExtensions.Setting.Gap">
                <spacing>8</spacing>
            </li>
            <li Class="XmlExtensions.Setting.DrawColor">
                <key>colorKey</key> <!--Draw selected color-->
                <tooltip>Selected Color</tooltip>
            </li>
        </li>
        <li>
            <li Class="XmlExtensions.Setting.ColorWheel">
                <key>colorKey</key>
                <defaultValue>(255,255,255)</defaultValue>
            </li>
        </li>
        <li>
            <li Class="XmlExtensions.Setting.ColorPalette">
                <key>colorKey</key>
                <anchor>Left</anchor>
                <defaultValue>(255,255,255)</defaultValue>
                <colors>
                    <li>
                        <li>(255, 255, 255)</li>
                        <li>(0, 0, 0)</li>
                        <li>(128, 128, 128)</li>
                        <li>(255, 0, 0)</li>
                    </li>
                    <li>
                        <li>(0, 255, 0)</li>
                        <li>(0, 0, 255)</li>
                        <li>(255, 255, 0)</li>
                        <li>(255, 165, 0)</li>
                    </li>
                    <li>
                        <li>(128, 0, 128)</li>
                        <li>(0, 255, 255)</li>
                        <li>(255, 192, 203)</li>
                        <li>(139, 69, 19)</li>
                    </li>
                </colors>
            </li>
        </li>
    </settings>
</li>
```


