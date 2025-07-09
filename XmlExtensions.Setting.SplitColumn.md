```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <split>default = 0.5</split>
    <width>default = null</width>
    <gapSize>default = 6</gapSize>
    <drawLine>default = false</drawLine>
    <anchor>default = Top</anchor>
    <leftCol>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </leftCol>
    <rightCol>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </rightCol>
</li>
```
# Description
`XmlExtensions.Setting.SplitColumn` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It splits the settings menu into two columns, and puts settings on either side. The height of the columns will automatically fit to the settings listed within it.

The height of this setting is equal to the maximum of the heights of both columns.

# Parameters
* `float split = 0.5`: The fraction of the total width that the left column will occupy.

* `float width = null`: If this is provided, then this will be width of left column, in pixels.

* `int gapSize = 6`: The size of the gap, in number of pixels, in between the two columns.

* `bool drawLine = false`: If this is true, then a vertical line will be drawn in between the two columns.

* `Anchor anchor = Top`: How to position the content of the shorter column, relative to the taller one. Can be `Top`, `Middle`, or `Bottom`. (See [Setting.SplitColumns](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.SplitColumns#example) for an example.)

* `List<SettingContainer> leftCol`: The list of settings that will appear in the left column. 

* `List<SettingContainer> rightCol`: The list of settings that will appear in the right column. 

# Example
Placing a label next to a slider, rather than above it:
```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <leftCol>
	<li Class="XmlExtensions.Setting.Text">
	    <text>The value you have selected is: {someKey1}</text>
	    <keys>
		<li>someKey1</li>
	    </keys>
	</li>					
    </leftCol>
    <rightCol>
        <li Class="XmlExtensions.Setting.Gap">
	    <spacing>4</spacing> <!--In order to align it better-->
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>someKey1</key>
	    <defaultValue>1.5</defaultValue>
	    <min>0</min>
	    <max>3</max>
	</li>
    </rightCol>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132078011-5a01c24c-3a08-4837-b229-b197c8c7d163.png)