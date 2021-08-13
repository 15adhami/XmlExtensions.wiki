```xml
<Operation Class="XmlExtensions.Setting.SplitColumn">
    <leftCol>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </leftCol>
    <rightCol>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
        <!--Settings here-->
    </rightCol>
    <split>default = 0.5</split>
</Operation>
```
# Description
`XmlExtensions.Setting.SplitColumn` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It splits the settings menu into two columns, and puts settings on either side. The height of the columns will automatically fit to the settings listed.

# Parameters
* `List<SettingContainer> leftCol`: The list of settings that will appear in the left column. 

* `List<SettingContainer> rightCol`: The list of settings that will appear in the right column. 

* `float split = 0.5`: The fraction of the total width that the left column will occupy.

# Example


