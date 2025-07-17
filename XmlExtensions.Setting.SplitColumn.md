```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <split>default = 0.5</split>
    <width>default = null</width>
    <gapSize>default = 6</gapSize>
    <drawLine>default = false</drawLine>
    <anchor>default = Top</anchor>
    <padColumns>
        <li>default = 0</li>
        <li>default = 0</li>
    </padColumns>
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

* `Anchor anchor = Top`: How to position the content of the shorter column, relative to the taller one. Can be `Top`, `Middle`, `Bottom`, or `Aligned`. If `Aligned`, then settings are drawn row-by-row, aligned by their centers. `Setting.Group` can help you align settings better. (See example below, another example is located in `Setting.SplitColumns`)

* `List<float> padColumns = [0, 0]`: If provided, then padding will be added to the top of all columns. Takes place after positioning via Anchor (see example below). The first value corresponds to the padding of the left column, the second value is the padding for the right column. If skipped, then no padding will be applied.

* `List<SettingContainer> leftCol`: The list of settings that will appear in the left column. 

* `List<SettingContainer> rightCol`: The list of settings that will appear in the right column. 

# Examples
1. A simple example of placing checkboxes in two columns:
```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <leftCol>
	<li Class="XmlExtensions.Setting.Checkbox">
	    <key>someKey1</key>
            <label>someLabel1</label>
	    <defaultValue>true</defaultValue>
	</li>
	<li Class="XmlExtensions.Setting.Checkbox">
	    <key>someKey2</key>
            <label>someLabel2</label>
	    <defaultValue>false</defaultValue>
	</li>
    </leftCol>
    <rightCol>
	<li Class="XmlExtensions.Setting.Checkbox">
	    <key>someKey3</key>
            <label>someLabel1=3</label>
	    <defaultValue>false</defaultValue>
	</li>
	<li Class="XmlExtensions.Setting.Checkbox">
	    <key>someKey4</key>
            <label>someLabel4</label>
	    <defaultValue>false</defaultValue>
	</li>
    </rightCol>
</li>
```


2. Placing labels next to sliders, rather than above them:
```xml
<li Class="XmlExtensions.Setting.SplitColumn">
    <anchor>Aligned</anchor> <!--We want to align each setting, row-by-row-->
    <padColumns>
        <li>0</li> <!--We do not want to add any padding to the first column-->
        <li>4</li> <!--In order to perfectly align the text with the sliders, we need to move all sliders down by 4 pixels-->
    </padColumns>
    <leftCol>
	<li Class="XmlExtensions.Setting.Text">
	    <text>The value you have selected is: {someKey1}</text>
	    <keys>
		<li>someKey1</li>
	    </keys>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>The value you have selected is: {someKey2}</text>
	    <keys>
		<li>someKey2</li>
	    </keys>
	</li>	
    </leftCol>
    <rightCol>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>someKey1</key>
	    <defaultValue>1.5</defaultValue>
	    <min>0</min>
	    <max>3</max>
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>someKey2</key>
	    <defaultValue>2</defaultValue>
	    <min>0</min>
	    <max>3</max>
	</li>
    </rightCol>
</li>
```
![image](https://github.com/user-attachments/assets/61a2e0fe-075b-409a-8031-697af3e06fe3)