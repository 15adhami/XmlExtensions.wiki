```xml
<li Class="XmlExtensions.Setting.*">
    <padAbove>default = 0</padAbove>
    <padBelow>default = 0</padBelow>
    <padLeft>default = 0</padLeft>
    <padRight>default = 0</padRight>
    <translateX>default = 0</translateX>
    <color>default = null</color>
    <minHeight>default = 0</minHeight>
    <allowSearch>default = true</allowSearch>
    <addDefaultSpacing>default = true</addDefaultSpacing>
    <showDimensions>default = false</showDimensions>
    <tag>default = null</tag>
</li>
```
# Description
There are several parameters which can be used in any setting available in XML Extensions. In order to reduce clutter and redundancy on the Wiki, all the shared parameters are shown here. These parameters are very useful and can greatly increase the ease of creating and customizing your settings menu.

All of these parameters can be applied to any setting, even ones such as `Setting.SplitColumn` and `Setting.Section` which contain other settings.

# Parameters
* `float padAbove = 0`: The number of pixels to pad above the setting. 

* `float padBelow = 0`: The number of pixels to pad below the setting. 

* `float padLeft = 0`: The number of pixels to pad to the left of the setting.

* `float padRight = 0`: The number of pixels to pad to the right of the setting.

* `float translateX = 0`: The amount of pixels to translate the setting horizontally. Positive numbers move towards the right. (`translateY` still in development, scrollViews and other such settings make the implementation a bit more tricky)

* `Color color = null`: If provided, will draw the Setting with the provided color. Will override the current color placed by `Setting.SetColor`. If the Setting contains other Settings (such as `Setting.Group` or `Setting.SplitColumn`), then it will be applied to all contained Settings, unless the Setting also has a `<color>` node defined.

* `float minHeight = 0`: If provided, the minimum height of the setting. An example is to ensure that each `Setting.Section` contained in different tabs in a `Setting.TabView` are always the same height, no matter which settings are contained in them.

* `bool allowSearch = true`: If `false`, then this Setting will excluded from searches from `Setting.Searchbox`.

* `bool addDefaultSpacing = true`: If `true`, then the default spacing will added below the setting. However, by default each SettingsMenuDef has `defaultSpacing = 0`. So this is useful if you want to add spacing between all settings except a few.

* `showDimensions = false`: If set to `true`, then an outline will be drawn of the `Rect` that the setting is contained in, along with any padding that you may have added, and displays the dimensions. Used to help align settings in your menu.

* `string tag = null`: This parameter is used to name settings for later reference. It's main use is that it makes it easier to target specific settings via xpath for patching, or to reference in [Action.ChangeKey](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.ChangeKey).

# Example
A basic example of using padding to easily resize and position a button to our liking:
```xml
<li Class="XmlExtensions.Setting.ResetSettings">
    <padRight>700</padRight> <!-- Added padding -->
    <padBelow>6</padBelow>   <!-- Added padding -->
</li>
<li Class="XmlExtensions.Setting.Section">
    <settings>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey1</key>
            <defaultValue>1.5</defaultValue>
            <label>You have chosen: {key}</label>
            <min>0</min>
            <max>3</max>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey2</key>
            <defaultValue>1.0</defaultValue>
            <label>You have chosen: {key}</label>
            <min>0</min>
            <max>3</max>
        </li>
    </settings>
</li>
```


![image](https://github.com/user-attachments/assets/68993939-a49d-4313-91af-b263fcab5a91)

For comparison, this is how it looks like with the padding removed:
```xml
<li Class="XmlExtensions.Setting.ResetSettings"/> <!-- No padding -->
<li Class="XmlExtensions.Setting.Section">
    <settings>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey1</key>
            <defaultValue>1.5</defaultValue>
            <label>You have chosen: {key}</label>
            <min>0</min>
            <max>3</max>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey2</key>
            <defaultValue>1.0</defaultValue>
            <label>You have chosen: {key}</label>
            <min>0</min>
            <max>3</max>
        </li>
    </settings>
</li>
```
![image](https://github.com/user-attachments/assets/277449f0-fcfe-4d6f-badc-549bf3507a8e)