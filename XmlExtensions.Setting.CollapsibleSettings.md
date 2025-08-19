```xml
<li Class="XmlExtensions.Setting.CollapsibleSettings">
    <label></label>
    <tooltip>default = null</tooltip>
    <headerFont>default = Small</headerFont>
    <defaultState>default = Closed</defaultState>
    <anchor>default = Left</anchor>
    <settings>
        <li Class="XmlExtensions.Setting.*">
        </li>
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.CollapsibleSettings` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It will create a collapsible settings menu which the user can click to open/close a list of settings.

# Parameters
* `string label`: The label to be displayed as the header.

* `string tooltip = null`: If provided, this text will be shown as a tooltip when you hover your mouse over the heading.

* `GameFont headerFont = Small`: The font size for the header of the `CollapsibleSettings`. Can be `Tiny`, `Small`, or `Medium`.

* `State defaultState = Closed`: The default state of the `CollapsibleSettings` each time the settings menu is opened. Can be `Open` or `Closed`.

* `Anchor anchor = Left`: The position of the label in the heading. Can be `Left` or `Middle`.

* `List<SettingContainer> settings`: The list of settings that will be displayed when the collapsible settings is toggled open.

# Example
An example of using `Setting.CollapsibleSettings`. We used a `Setting.Group` along with the `<padLeft>` tag to create an indentation (code provided for Header 3 only):
```xml
<li Class="XmlExtensions.Setting.Gap">
    <spacing>12</spacing>
</li>
<li Class="XmlExtensions.Setting.CollapsibleSettings">
    <label>Header 3</label>
    <headerFont>Medium</headerFont>
    <defaultState>Open</defaultState>
    <settings>
        <li Class="XmlExtensions.Setting.Group">
            <padLeft>24</padLeft>
            <settings>
                <li Class="XmlExtensions.Setting.Text">
                    <text>Animals</text>
                </li>
                <li Class="XmlExtensions.Setting.Text">
                    <text>Mechs</text>
                </li>
                <li Class="XmlExtensions.Setting.CollapsibleSettings">
                    <label>More Collapsible Settings</label>
                    <settings> <!-- Settings here -->
                    </settings>
                </li>
            </settings>
        </li>
    </settings>
</li>
<li Class="XmlExtensions.Setting.Gap">
    <spacing>12</spacing>
</li>
```
![image](https://github.com/user-attachments/assets/c01cd15b-5ba4-4642-9599-b4fc440f4429)

Another example of putting each setting in a `Setting.Section`:
![image](https://github.com/user-attachments/assets/1c910a82-7d2a-4001-bce0-69d0f5f59ea2)