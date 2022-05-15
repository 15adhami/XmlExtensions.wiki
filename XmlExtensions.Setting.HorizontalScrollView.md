```xml
<li Class="XmlExtensions.Setting.HorizontalScrollView">
    <innerWidth>default = 1000</innerWidth>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.HorizontalScrollView` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will create a horizontal scrollbar, with the given width.

# Parameters
* `int innerWidth = 1000`: The height of the ScrollView in pixels.

* `List<SettingContainer> settings`: The list of settings that will be displayed in the ScrollView.

# Example
```xml
<li Class="XmlExtensions.Setting.HorizontalScrollView">
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>text here</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>more text here</text>
	</li>
    </settings>
</li>
```