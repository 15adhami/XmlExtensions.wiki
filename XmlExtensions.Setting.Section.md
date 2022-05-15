```xml
<li Class="XmlExtensions.Setting.Section">
    <height>default = -1</height>
    <padding>default = 4</padding>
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