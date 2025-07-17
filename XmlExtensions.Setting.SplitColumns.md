```xml
<li Class="XmlExtensions.Setting.SplitColumns">
    <gapSize>default = 6</gapSize>
    <drawLine>default = false</drawLine>
    <splits>
        <li>default = 0.5</li>
        <!--As many splits as you want (incompatible with widths)-->
    </splits>
    <widths>
        default = null
        <!--As many widths as you want (incompatible with splits)-->
    </widths>
    <anchors>
        <li>default = Top</li>
        <!--Same number as number of columns-->
    </anchors>
    <padColumns>
        <li>default = 0</li>
        <!--Same number as number of columns-->
    </padColumns>
    <settings>
        <li>
            <li Class="XmlExtensions.Setting.*">
            </li>
            <!--As many settings as you want-->
        </li>
        <!--As many lists of settings as the number of columns (splits + 1)-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.SplitColumns` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It allows you to create an arbitrary number of columns. The lists `<splits>` or `<widths>` are used to determine how wide each column is. The final column will take up any remaining width. Read below for a better understanding of its usage.

# Parameters
* `int gapSize = 6`: The size of the gap in between the columns, in pixels.

* `bool drawLine = false`: If true, a vertical line will be drawn in between every column.

* `List<float> splits = { 0.5 }`: The list of splits given as ratios. The way it is interpreted is that the first element is how much space the first column takes up. The next element is the size of the next column, and so on. Finally, any remaining space is given to the final column. The default is a list that only contains the number 0.5, so it will create two columns of equal size. (Example: {0.3, 0.3} will create three columns where the third one takes 0.4 of the total width)

* `List<float> widths = null`: Same as above, but it is defined in terms of number of pixels rather than ratios.

* `List<Anchor> anchors = { Top }`: How to position each column relative to the tallest one. Number of elements needs to be equal to the number of columns, but will default to `Top` if not provided. Each element can be `Top`, `Middle`, `Bottom`, or `Aligned`. If using `Aligned`, at least two columns must be set to `Aligned`. `Setting.Group` can help you align settings better. (See `Setting.SplitColumn` for an example of `Aligned`)

* `List<float> padColumns = [0]`: If provided, then padding will be added to the top of all columns. Takes place after positioning via Anchor. The first value corresponds to the padding of the first column, the second value is the padding for the second column, etc. If skipped, then no padding will be applied. (See `Setting.SplitColumn` for an example)

* `List<List<SettingContainer>> settings`: This is a list of lists of settings. Each list of setting is for its corresponding column. Therefore the first list is for the first column, the second list is for the second column, etc. So the total number of lists of settings you need to provide is the number of columns, which is the number of splits + 1.

# Example
Creating a color selection panel; the SplitColumns is used to position all of the UI elements:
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
        <li> <!--Column one-->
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

        <li> <!--Column two-->
            <li Class="XmlExtensions.Setting.ColorWheel">
                <key>colorKey</key>
                <defaultValue>(255,255,255)</defaultValue>
            </li>
        </li>

        <li> <!--Column three-->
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