```xml
<Operation Class="XmlExtensions.Setting.*">
    <padAbove>default = 0</padAbove>
    <padBelow>default = 0</padBelow>
    <padLeft>default = 0</padLeft>
    <padRight>default = 0</padRight>
    <addDefaultSpacing>default = true</addDefaultSpacing>
    <tag>default = null</tag>
</Operation>
```
# Description
There are several parameters which can be used in any setting available in XML Extensions. In order to reduce clutter and redundancy on the Wiki, all the shared parameters are shown here. These parameters are very useful and can greatly increase the ease of creating and customizing your settings menu.

Padding allows you to accurately move and position specific settings. Vertical padding simply adds additional empty pixels to the setting's height, while the horizontal padding decreases the width of the `Rect` which the setting is drawn in. This can be used to easily resize and/or position settings very accurately.

# Parameters
* `float padAbove = 0`: The amount of padding, in number of pixels, to put above the setting. 

* `float padBelow = 0`: The amount of padding, in number of pixels, to put below the setting. 

* `float padLeft = 0`: The amount of padding, in number of pixels, to put to left of the setting.

* `float padRight = 0`: The amount of padding, in number of pixels, to put to the right of the setting.

* `bool addDefaultSpacing = true`: If `true`, then the default spacing will added below the setting. However, by default each SettingsMenuDef has `defaultSpacing = 0`. So this is useful if you want to add spacing to all settings but just a few.

* `string tag = null`: This parameter does nothing. It's main use is that you can put anything you want in here, which allows you to make it easier to target specific settings via xpath for patching.