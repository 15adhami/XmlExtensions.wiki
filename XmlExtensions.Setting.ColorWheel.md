```xml
<li Class="XmlExtensions.Setting.ColorWheel">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <wheelSize>default = 128</wheelSize>
    <brightnessWidth>default = 12</brightnessWidth>
    <gapSize>default = 16</gapSize>
    <brightnessLocation>default = Left</brightnessLocation>
    <anchor>default = Middle</anchor>
</li>
```
# Description
`XmlExtensions.Setting.ColorWheel` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates color selection wheel along with a brightness bar.

# Parameters
* `string key`: This is the key of the setting you want to assign. Must be a color value.

* `bool defaultValue = null`: The default value of this setting.

* `float wheelSize = 128`: The diameter of the wheel.

* `float brightnessWidth = 12`: The width of the brightness bar.

* `float gapSize = 16`: The number of pixels between the brightness bar and the color wheel.

* `Location brightnessLocation = Left`: The location of the brightness bar relative to the color wheel. Can be `Left`, `Right`, `Up`, or `Down`.

* `Anchor anchor = Middle`: Where to anchor the color wheel. Can be `Left`, `Middle`, or `Right`.

# Example
Creating a color selection panel, the ColorWheel is in the center column: (you can also add an Action.DisplayWindow to the DrawColor so it opens a popup window with a color selection panel for that particular color when clicked; this can be copied repeatedly to get an entire custom palette from the user)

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


