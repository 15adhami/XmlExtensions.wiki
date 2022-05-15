```xml
<li Class="XmlExtensions.Setting.MiddleColumn">
    <split>default = 0.5</split>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.MiddleColumn` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a column in the middle of the current rectangle.

Useful if you are trying to create a simple settings menu, and don't need all the extra space.

# Parameters
* `float split = 0.5`: The fraction of the total width that the column will occupy.

* `List<SettingContainer> settings`: The list of settings that will appear in the column.

# Example
This setting is mostly useful for simple settings menus that only need a small list of settings and don't require the space of the full menu:
```xml
<li Class="XmlExtensions.Setting.MiddleColumn">
    <settings>
	<li Class="XmlExtensions.Setting.Section">
	    <settings>
		<li Class="XmlExtensions.Setting.Text">
		    <text>Example Mod</text>
		    <font>Medium</font>
		    <anchor>Middle</anchor>
		</li>
		<li Class="XmlExtensions.Setting.GapLine"/>
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkboxkey1</key>
		    <defaultValue>true</defaultValue>
		    <label>Checkbox 1</label>
		</li>
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkboxkey2</key>
		    <defaultValue>true</defaultValue>
		    <label>Checkbox 2</label>
		</li>
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkboxkey3</key>
		    <defaultValue>false</defaultValue>
		    <label>Checkbox 3</label>
		</li>
		<li Class="XmlExtensions.Setting.GapLine"/>
		<li Class="XmlExtensions.Setting.RadioButtons">
		    <key>radioKey</key>
		    <defaultValue>1</defaultValue>
		    <buttons>
			<li>
			    <value>1</value>
			    <label>Option 1</label>
			</li>
			<li>
			    <value>2</value>
			    <label>Option 2</label>
			</li>
		    </buttons>
		</li>
		<li Class="XmlExtensions.Setting.GapLine"/>
		<li Class="XmlExtensions.Setting.ResetSettings"/>
	    </settings>
	</li>
    </settings>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/135549396-57a048f1-ff54-463d-8cfb-7d325ea754e7.png)