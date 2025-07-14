```xml
<li Class="XmlExtensions.Setting.ColorPalette">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <colorSize>default = 22</colorSize>
    <spacing>default = 2</spacing>
    <anchor>default = Middle</anchor>
    <colors>
        <!--Rows here-->
        <li>
            <!--Colors here-->
            <li>...</li>
        </li>
        ...
    </colors>
</li>
```
# Description
`XmlExtensions.Setting.ColorPalette` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a grid of colors to select from.

# Parameters
* `string key`: This is the key of the setting you want to assign. Must be a color value.

* `bool defaultValue = null`: The default value of this setting.

* `float colorSize = 22`: The size of each color.

* `float spacing = 2`: The number of pixels between each color.

* `Anchor anchor = Middle`: The position to anchor the colors. Can be `Left`, `Middle`, or `Right`.

* `List<List<Colors>>`: The grid of colors to display. Each row can have a different number of color.

# Example
Creating a color selection panel, the ColorPalette is the collection of colors in the right column: (you can also add an Action.DisplayWindow to the DrawColor so it opens a popup window with a color selection panel for that particular color when clicked; this can be copied repeatedly to get an entire custom palette from the user)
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
                <key>colorKey</key>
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


