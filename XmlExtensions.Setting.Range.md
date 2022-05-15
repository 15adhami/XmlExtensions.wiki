```xml
<li Class="XmlExtensions.Setting.Range">
    <key></key>
    <key2>default = null</key2>
    <defaultValue>default = null</defaultValue>
    <min></min>
    <max></max>
    <decimals>default = 0</decimals>
</li>
```
# Description
`XmlExtensions.Setting.Range` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a float range selector in the mod settings window, to edit the value associated with `key`.

The default height of this setting, not including any extra spacing, is 28px.

# Parameters
* `string key`: This is the key of the setting value you want to assign to this range assignor.

* `string key2 = null`: If this is provided, then the smaller value of the range will be assigned to `key`, and the larger value will be assigned to `key2`, instead of the entire range being assigned just to `key`.

* `FloatRange defaultValue = null`: The default value of this setting.

* `float min`: The minimum value of the slider.

* `float max`: The maximum value of the slider.

* `int decimals = 0`: The number of decimal places to round the numbers to. Set to 0 to round to integers.

# Example
```xml
<li Class="XmlExtensions.Setting.Range">
    <key>someKey1</key>
    <defaultValue>2~4</defaultValue>
    <min>1</min>
    <max>5</max>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132069653-6cfb7c00-473f-4cf8-8981-26606119cce8.png)
