```xml
<li Class="XmlExtensions.Setting.TabView">
    <rows>default = 1</rows>
    <defaultTab>default = 1</defaultTab>
    <tabs>
        <li>
            <label>Tab label here</label>
            <settings>
                <li Class="XmlExtensions.Setting.*">
                </li>
                <!--As many settings in this tab as you want-->
            </settings>
        </li>
        <!--As many tabs as you want-->
    </tabs>
</li>
```
# Description
`XmlExtensions.Setting.TabView` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a bar of tabs, and displays settings under each of them depending on which tab is currently selected. Each tab has a label and a list of settings that will be associated with it.

[Setting.EmbedMenu](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.EmbedMenu) is useful to allow you to define each tab within its own XML file.

The total height is 31px times the number of rows.

# Parameters
* `int rows = 1`: The number of rows of tabs.

* `int defaultTab = 1`: The index of the default tab to be displayed when the menu is opened. 1-indexed.

* `List<Tab> tabs`: The list of tabs that will be displayed.

# Example
1. Here is a simple example of showing two tabs that display the current tab that is selected.
```xml
<li Class="XmlExtensions.Setting.TabView">
    <tabs>
        <li>
            <label>Tab 1</label>
            <settings>
                <li Class="XmlExtensions.Setting.Text">
                    <text>You have selected tab 1</text>
                </li>
            </settings>
        </li>
        <li>
            <label>Tab 2</label>
            <settings>
                <li Class="XmlExtensions.Setting.Text">
                    <text>You have selected tab 2</text>
                </li>
            </settings>
        </li>
    </tabs>
</li>
```
![image](https://user-images.githubusercontent.com/35755361/132083599-b3b41efe-5ef1-49fd-afaf-69fa3d6f16b7.png)

2. Using `EmbedMenu` will allow you to define each tab within its own SettingsMenuDef: (Do not give these menus a `label`)
```xml
<li Class="XmlExtensions.Setting.TabView">
    <tabs>
        <li>
            <label>Tab 1</label>
            <settings>
                <li Class="XmlExtensions.Setting.EmbedMenu">
                    <menu>ExampleMod_Tab1</menu> <!-- defName of the SettingsMenuDef for tab 1 -->
                </li>
            </settings>
        </li>
        <li>
            <label>Tab 2</label>
            <settings>
                <li Class="XmlExtensions.Setting.EmbedMenu">
                    <menu>ExampleMod_Tab2</menu> <!-- defName of the SettingsMenuDef for tab 2 -->
                </li>
            </settings>
        </li>
    </tabs>
</li>
```