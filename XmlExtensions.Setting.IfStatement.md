```xml
<Operation Class="XmlExtensions.Setting.IfStatement">
    <condition Class="XmlExtensions.Boolean.Something">
        <!--XmlExtensions.Boolean patch here-->
    </condition>
    <evalFrequency>default = Realtime</evalFrequency>
    <caseTrue> 
        <!--Settings here-->
    </caseTrue>
    <caseFalse> 
        <!--Settings here-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.Setting.IfStatement` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will check to see whether a given condition is true or false, and display different settings depending on that value. This setting allows your menu to be much more dynamic and react to what the user is doing in real-time. Or it can be used to configure your menu depending on any condition during boot.

# Parameters
* `Boolean condition`: The Boolean condition that will be checked.

* `Frequency evalFrequency = Realtime`: How often should the condition be checked. Can be `OnLoad`, which checks the condition only a single time immediately after all patch operations are done; `PreOpen`, which checks the condition right before the user opens your settings menu; or `Realtime`, which checks the condition as long as your menu is open.

* `List<SettingContainer> caseTrue`: The list of settings that will be displayed if the condition is true.

* `List<SettingContainer> caseFalse`: The list of settings that will be displayed if the condition is false.

# Example
In this example, we display different text depending on what the value of a key is, in real-time:
```xml
<li Class="XmlExtensions.Setting.IfStatement">
    <condition Class="XmlExtensions.Boolean.Comparison">
        <modId>your.modId</modId>
        <value1>someKey</value1>
        <value2>2</value2>
        <isKey1>true</isKey1>
        <relation>geq</relation>
    </condition>
    <caseTrue>
        <li Class="XmlExtensions.Setting.Text">
            <text>The setting is greater than or equal to 2</text>
        </li>
    </caseTrue>
    <caseFalse>
        <li Class="XmlExtensions.Setting.Text">
            <text>The setting is smaller than 2</text>
        </li>
    </caseFalse>
</li>
```
