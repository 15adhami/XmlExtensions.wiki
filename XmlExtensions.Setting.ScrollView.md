```xml
<li Class="XmlExtensions.Setting.ScrollView">
    <height>default = 72</height>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.ScrollView` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will create a scrolling view with the given height, and draw all the given settings within that view. You may place any settings within a ScrollView, including other ScrollViews.

# Parameters
* `int height = 72`: The height of the ScrollView in pixels.

* `List<XmlExtensions.Setting> settings`: The list of settings that will be displayed in the ScrollView.

# Example
```xml
<li Class="XmlExtensions.Setting.ScrollView">
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>text here</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>more text here</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>even more text here</text>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>too many lines, need to scroll</text>
	</li>
    </settings>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132069922-145ad34f-3431-4cc4-b1b5-aa3f41c0f28a.png)