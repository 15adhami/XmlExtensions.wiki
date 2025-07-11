```xml
<li Class="XmlExtensions.Setting.Group">
    <tag>default = null</tag>
    <settings>
        <li Class="XmlExtensions.Setting.Something">
        </li>
        <!--As many settings as you want-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.Group` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It does nothing by itself, but allows you to more easily group together settings to reference via xpath, if you are applying patch operations to your menu, for example.

It can also be used alongside `<padLeft>` and `<padRight>` to quickly make a column of a specific size. (See [here](https://github.com/15adhami/XmlExtensions/wiki/Parameters-Common-Among-All-Settings)).


# Parameters
* `List<SettingContainer> settings`: The list of settings in this group.
