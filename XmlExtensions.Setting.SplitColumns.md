```xml
<li Class="XmlExtensions.Setting.SplitColumns">
    <gapSize>default = 6</gapSize>
    <drawLine>default = false</drawLine>
    <splits>
        <li>default = 0.5</li>
        <!--As many splits as you want-->
    </splits>
    <settings>
        <li>
            <li Class="XmlExtesions.Setting.SomeSetting">
            </li>
            <!--As many settings as you want-->
        </li>
        <!--As many lists of settings as the number of columns (splits + 1)-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.SplitColumns` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It allows you to create an arbitrary number of columns. The list `<splits>` is a list of floats that represent how large each column is. The final column will take up the remaining space. Read below for a better understanding of its usage.

# Parameters
* `int gapSize = 6`: The size of the gap in between the columns, in pixels.

* `bool drawLine = false`: If true, a vertical line will be drawn in between every column.

* `List<float> splits = { 0.5 }`: The list of splits. The way it is interpreted is that the first element is the proportion of the first column's width compared to the entire width. The next element is the proportion of the next column, and so on. Finally, any remaining space is given to the final column. Therefore, the default list is just the number 0.5, so it will create two columns of equal size.

* `List<List<SettingContainer>> settings`: This is a list of lists of settings. Each list of setting is for its corresponding column. Therefore the first list is for the first column, the second list is for the second column, etc. So the total number of lists of settings you need to provide is the number of columns, which is the number of splits + 1.

# Example
Creating three columns of equal size:
```xml
<li Class="XmlExtensions.Setting.SplitColumns">
    <splits>
        <li>0.3333</li>
        <li>0.3333</li>
    </splits>
    <settings>
        <li>
            <!--Settings for column 1 here-->
        </li>
        <li>
            <!--Settings for column 2 here-->
        </li>
        <li>
            <!--Settings for column 3 here-->
        </li>
    </settings>
</li>
```