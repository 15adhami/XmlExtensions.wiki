```xml
<li Class="XmlExtensions.Setting.EmbedMenu">
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Setting.DisplayMenu` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It is used to make it easier to manage large SettingsMenuDefs. It essentially copy/pastes all of the settings from the given menu. This allows you to define you menu across multiple XML files, rather than having to manage a single large file.

Normally you do not need to give a `defName` to your SettingsMenuDef because XML Extensions automatically will assign one to it. But if you plan to use `Setting.EmbedMenu`, you should manually give each menu a different `defName`. Make sure only one of your `SettingsMenuDefs` has a `label`, otherwise they will appear under the Mod settings menu as well.

# Parameters
* `string menu`: The defName of the SettingsMenuDef you want to display the settings of.

# Example
1. There are many uses for this, but one possible use is to have an in-game changelog. You can use a `Setting.ScrollView` (or organize it however else you want), and display a changelog that is stored in it's own SettingsMenuDef, as a submenu. This makes it very easy to maintain your changelog, as you may define this SettingsMenuDef in it's own .xml file. To make a menu a submenu, don't define the `<label>` node within it's SettingsMenuDef.
```xml
<li Class="XmlExtensions.Setting.ScrollView">
    <settings>
        <li Class="XmlExtensions.Setting.EmbedMenu">
            <menu>ExampleMod_ChangeLog</menu> <!--Define the changelog in a separate xml file-->
        </li>
    </settings>
</li>
```