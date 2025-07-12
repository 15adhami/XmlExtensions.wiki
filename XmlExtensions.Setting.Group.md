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
`XmlExtensions.Setting.Group` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It does nothing by itself, but has a few advanced uses. Its main use is that is allows you to treat multiple settings as a single setting. Here are some example applications:

It allows you to more easily group together settings to reference via xpath, if you are applying patch operations to your menu, for example.

It can also be used alongside `<padLeft>` and `<padRight>` to quickly make a column of a specific size. (See [here](https://github.com/15adhami/XmlExtensions/wiki/Parameters-Common-Among-All-Settings)).

Another use for it is to help organize and group settings in `SplitColumn` with the `Aligned` anchor. It will group together multiple settings, and the `SplitColumn` will treat the whole group as a single setting when computing the alignment.


# Parameters
* `List<SettingContainer> settings`: The list of settings in this group.
