```xml
<li Class="XmlExtensions.Setting.EmbedMenu">
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is used to make it easier to manage large SettingsMenuDefs. It essentially copy/pastes all of the settings from the given menu. This allows you to define you menu across multiple XML files, rather than having to manage a single large file.

Normally you do not need to give a `defName` to your SettingsMenuDef because XML Extensions automatically will assign one to it. But if you plan to use `Setting.EmbedMenu`, you should manually give each menu a different `defName`.

Make sure only one of your `SettingsMenuDefs` has a `label`, otherwise they will all appear under the Mod settings menu as well.

# Parameters
* `string menu`: The defName of the SettingsMenuDef you want to display the settings of.

# Example
1. There are many uses for this, but one main use is define your settings menu across multiple XML files. In this example, we make it so we can define each tab in our `TabView` across multiple XML files:
```xml
<li Class="XmlExtensions.Setting.TabView">
    <tabs>
        <li>
            <label>Tab 1</label>
            <settings>
                <li Class="XmlExtensions.Setting.EmbedMenu">
                    <menu>my_modId_tab1_def</menu> <!--Make sure this SettingsMenuDef does not have a label-->
                </li>
            </settings>
        </li>
        <li>
            <label>Tab 2</label>
            <settings>
                <li Class="XmlExtensions.Setting.EmbedMenu">
                    <menu>my_modId_tab2_def</menu> <!--Make sure this SettingsMenuDef does not have a label-->
                </li>
            </settings>
        </li>
    </tabs>
</li>
```