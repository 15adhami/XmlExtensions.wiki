```xml
<Operation Class="XmlExtensions.Setting.SetColor">
    <color>default = (255,255,255)</color>
</Operation>
```
# Description
`XmlExtensions.Setting.SetColor` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It sets the GUI color of every setting following this one to the specified color.

# Parameters
* `Color color = (255,255,255)`: The color that the settings will be. 

# Example
Here is an example along with an image of the result:
```xml
<Operation Class="XmlExtensions.CreateSettings">
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>Stuff here is white</text>
	</li>
	<li Class="XmlExtensions.Setting.SetColor">
	    <color>(255,0,0)</color>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>Stuff here is red</text>
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>testFloat</key>
	    <defaultValue>0</defaultValue>
	    <label>value: {testFloat}</label>
	    <min>0</min>
	    <max>6</max>
	</li>
	<li Class="XmlExtensions.Setting.SetColor">
	    <color>(0,255,0)</color>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>Stuff here is green</text>
	</li>
	<li Class="XmlExtensions.Setting.ResetSettings" />
    </settings>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/129367500-90944658-ba72-46f9-8b7a-a0354d2406a6.png)