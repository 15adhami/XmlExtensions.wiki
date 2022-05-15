```xml
<li Class="XmlExtensions.Setting.EmbedMenu">
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is used to make it easier to manage large SettingsMenuDefs. It essentially copy/pastes all of the settings from the given menu.

For example, assume your menu has 4 tabs, and each have a lot of settings. Then you can define each of the tab's settings in its own SettingsMenuDef, and simply call this setting in each of the 4 tabs instead. That way you can write the settings of each tab in their own separate XML files.

# Parameters
* `string menu`: The defName of the SettingsMenuDef you want to display the settings of.

# Example
There are many uses for this, but one possible use is to have an in-game changelog. You can use a `Setting.ScrollView` (or organize it however else you want), and display a changelog that is stored in it's own SettingsMenuDef, as a submenu. This makes it very easy to maintain your changelog, as you may define this SettingsMenuDef in it's own .xml file. To make a menu a submenu, simply don't define the `<label>` node within it's SettingsMenuDef.
```xml
<li Class="XmlExtensions.Setting.ScrollView">
    <settings>
        <li Class="XmlExtensions.Setting.EmbedMenu">
            <menu>ExampleMod_ChangeLog</menu> <!--Define the changelog in a separate xml file-->
        </li>
    </settings>
</li>
```