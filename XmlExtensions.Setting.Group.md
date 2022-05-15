```xml
<li Class="XmlExtensions.Setting.Group">
    <settings>
        <li Class="XmlExtensions.Setting.Something">
        </li>
        <!--As many settings as you want-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.Group` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It does nothing by itself, but allows you to more easily group together settings to reference via xpath, if you are applying patch operations to your menu, for example.

Every setting (including this one) also has an additional node called `<tag>` which stores a string to help you reference with xpath as well.

# Parameters
* `List<SettingContainer> settings`: The list of settings in this group.
