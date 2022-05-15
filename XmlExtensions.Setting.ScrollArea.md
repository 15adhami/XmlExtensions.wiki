```xml
<li Class="XmlExtensions.Setting.ScrollArea">
    <height>default = 144</height>
    <innerWidth>default = 1000</innerWidth>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.ScrollArea` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will create a horizontal scrollbar, with the given width, and a vertical scroll bar, with the given height. All the settings given will fit in resulting rectangle.

# Parameters
* `float height = 144`: The height of the ScrollArea, in pixels.

* `float innerWidth = 1000`: The inner width of the rectangle the settings will be drawn in.

* `List<SettingContainer> settings`: The list of settings that will be displayed in the ScrollArea.

# Example
```xml
<li Class="XmlExtensions.Setting.ScrollArea">
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>text here</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>more text here</text>
	</li>
        <!--Many more settings-->
    </settings>
</li>
```