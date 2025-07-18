```xml
<li Class="XmlExtensions.Action.ChangeKey">
    <key></key>
    <defaultValue>default = null</defaultValue>
    <tags>
        <!-- List of tags here -->
    </tags>
</li>
```
# Description
`XmlExtensions.Action.ChangeKey` is an Action which allows you to dynamically reassign the key used by one or more settings at runtime. This lets you reuse the same setting elements (such as color pickers or sliders) to control different saved values depending on user interaction.

This is especially useful when:

* You want a single UI panel (e.g. a color picker) to edit multiple values

* You want to avoid duplicating UI code for similar settings

# Parameters
* `string key`: This is the key you want to assign to the Setting(s).

* `string defaultValue = null`: The default value of this setting. Normally can skip if you already assigned one elsewhere, but putting it here again guarantees no bugs involving un-initialized keys.

* `list<string> tags` The list of tags of the Settings that you want to reassign. If multiple Settings are associated with the same tag, then they will all have their keys changed.

# Example
In this example, we will take the same color selection panel that is in the example for [ColorWheel](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.ColorWheel) and [ColorPalette](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.ColorPalette), and make it so that it can be used to assign multiple colors. We will make it so that we can select two different colors with the same panel by clicking one of two colors we want to change:

![image](https://github.com/user-attachments/assets/fbfd3228-d245-4f42-b971-09be64c95c95)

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
                <tag>colorPanel</tag> <!-- Assign the colorPanel tag -->
                <key>colorKey1</key>
                <defaultValue>(255,255,255)</defaultValue>
            </li>
            <li Class="XmlExtensions.Setting.Gap">
                <spacing>8</spacing>
            </li>
            <li Class="XmlExtensions.Setting.DrawColor">
                <tag>colorPanel</tag> <!-- Assign the colorPanel tag -->
                <key>colorKey1</key>
                <tooltip>Selected Color</tooltip>
            </li>
        </li>

        <li>
            <li Class="XmlExtensions.Setting.ColorWheel">
                <tag>colorPanel</tag> <!-- Assign the colorPanel tag -->
                <key>colorKey1</key>
                <defaultValue>(255,255,255)</defaultValue>
            </li>
        </li>

        <li>
            <li Class="XmlExtensions.Setting.ColorPalette">
                <tag>colorPanel</tag> <!-- Assign the colorPanel tag -->
                <key>colorKey1</key>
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

<li Class="XmlExtensions.Setting.Gap"/>

<li Class="XmlExtensions.Setting.SplitColumn">
    <anchor>Middle</anchor>
    <leftCol>
        <li Class="XmlExtensions.Setting.DrawColor">
            <key>colorKey1</key>
            <actions>
                <li Class="XmlExtensions.Action.ChangeKey">
                    <tags>
                        <li>colorPanel</li>
                    </tags>
                    <key>colorKey1</key> <!-- The color panel will be associated with colorKey1 -->
                    <defaultValue>(0,255,255)</defaultValue>
                </li>
            </actions>
        </li>
    </leftCol>
    <rightCol>
        <li Class="XmlExtensions.Setting.DrawColor">
            <key>colorKey2</key>
            <actions>
                <li Class="XmlExtensions.Action.ChangeKey">
                    <tags>
                        <li>colorPanel</li>
                    </tags>
                    <key>colorKey2</key> <!-- The color panel will be associated with colorKey2 -->
                    <defaultValue>(255,255,0)</defaultValue>
                </li>
            </actions>
        </li>
    </rightCol>
</li>
```


