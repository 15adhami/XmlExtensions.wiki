```xml
<li Class="XmlExtensions.Setting.*">
    <padAbove>default = 0</padAbove>
    <padBelow>default = 0</padBelow>
    <padLeft>default = 0</padLeft>
    <padRight>default = 0</padRight>
    <addDefaultSpacing>default = true</addDefaultSpacing>
    <showDimensions>default = false</showDimensions>
    <tag>default = null</tag>
</li>
```
# Description
There are several parameters which can be used in any setting available in XML Extensions. In order to reduce clutter and redundancy on the Wiki, all the shared parameters are shown here. These parameters are very useful and can greatly increase the ease of creating and customizing your settings menu.

All of these parameters can be applied to any setting, even ones such as `Setting.SplitColumn` which contain other settings.

# Parameters
* `float padAbove = 0`: The amount of padding, in number of pixels, to put above the setting. 

* `float padBelow = 0`: The amount of padding, in number of pixels, to put below the setting. 

* `float padLeft = 0`: The amount of padding, in number of pixels, to put to left of the setting.

* `float padRight = 0`: The amount of padding, in number of pixels, to put to the right of the setting.

* `bool addDefaultSpacing = true`: If `true`, then the default spacing will added below the setting. However, by default each SettingsMenuDef has `defaultSpacing = 0`. So this is useful if you want to add spacing to all settings but just a few.

* `showDimensions = false`: If set to `true`, then an outline will be drawn of the `Rect` that the setting is contained in, along with any padding that you may have added, and displays the dimensions. Used to help align settings in your menu.

* `string tag = null`: This parameter does nothing. It's main use is that you can put anything you want in here, which allows you to make it easier to target specific settings via xpath for patching.

# Example
A basic example of using padding to easily resize and position a button to our liking:
```xml
<li Class="XmlExtensions.Setting.ResetSettings">
    <padRight>700</padRight>
    <padBelow>6</padBelow>
</li>
<li Class="XmlExtensions.Setting.Section">
    <settings>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey1</key>
            <defaultValue>1.5</defaultValue>
            <label>You have chosen: {someKey1}</label>
            <min>0</min>
            <max>3</max>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey2</key>
            <defaultValue>1.0</defaultValue>
            <label>You have chosen: {someKey2}</label>
            <min>0</min>
            <max>3</max>
        </li>
    </settings>
</li>
```


![image](https://github.com/user-attachments/assets/68993939-a49d-4313-91af-b263fcab5a91)

For comparison, this is what it looks like with the padding removed:
```xml
<li Class="XmlExtensions.Setting.ResetSettings"/>
<li Class="XmlExtensions.Setting.Section">
    <settings>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey1</key>
            <defaultValue>1.5</defaultValue>
            <label>You have chosen: {someKey1}</label>
            <min>0</min>
            <max>3</max>
        </li>
        <li Class="XmlExtensions.Setting.Slider">
            <key>someKey2</key>
            <defaultValue>1.0</defaultValue>
            <label>You have chosen: {someKey2}</label>
            <min>0</min>
            <max>3</max>
        </li>
    </settings>
</li>
```
![image](https://github.com/user-attachments/assets/277449f0-fcfe-4d6f-badc-549bf3507a8e)