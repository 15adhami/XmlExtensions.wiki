```xml
<li Class="XmlExtensions.Setting.Section">
    <height>default = -1</height>
    <padding>default = 4</padding>
    <drawBorder>default = true</drawBorder>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.Section` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a grey-backgrounded box around the settings in the list.

# Parameters
* `int height = -1`: If provided, this is the height of the section. If this is negative, then the box will automatically fit to the size of the list of settings.

* `int padding = 4`: The number of pixels of padding for the settings inside of the section.

* `bool drawBorder = true`: Whether or not to draw a border around the section.

* `List<SettingContainer> settings`: The list of settings inside the section.

# Example
```xml
<li Class="XmlExtensions.Setting.Section">
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>1</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>2</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>3</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>4</text>
	</li>
    </settings>
</li>	
```
![image](https://user-images.githubusercontent.com/35755361/132639489-75d97c74-3ccc-40c2-85b8-59fbb62989e0.png)

We can also change the color of the section and remove the border to use it as a background:
```xml
<li Class="XmlExtensions.Setting.SetColor">
    <color>(120,120,120)</color> <!-- Using a dark background -->
</li>
<li Class="XmlExtensions.Setting.Section">
    <drawBorder>false</drawBorder>
    <settings>
        <li Class="XmlExtensions.Setting.SetColor"/>
        <li Class="XmlExtensions.Setting.Slider">
            <key>sliderKey1</key>
            <defaultValue>1.5</defaultValue>
            <min>0</min>
            <max>3</max>
            <label>The value you selected is: {key}</label>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>sliderKey2</key>
            <defaultValue>2.5</defaultValue>
            <min>0</min>
            <max>3</max>
            <label>The value you selected is: {key}</label>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>sliderKey3</key>
            <defaultValue>1.0</defaultValue>
            <min>0</min>
            <max>3</max>
            <label>The value you selected is: {key}</label>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>sliderKey4</key>
            <defaultValue>2.5</defaultValue>
            <min>0</min>
            <max>3</max>
            <label>The value you selected is: {key}</label>
        </li>
    </settings>
</li>
```

![image](https://github.com/user-attachments/assets/419e3d77-1806-4f73-a3c2-748d6cfc819f)

A different color:

![image](https://github.com/user-attachments/assets/bacfcf02-adc0-4dff-9603-11f83ae52605)