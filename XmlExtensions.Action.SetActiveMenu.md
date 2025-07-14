```xml
<li Class="XmlExtensions.Action.SetActiveMenu">
    <menu></menu>
</li>
```
# Description
`XmlExtensions.Action.SetActiveMenu` is an action that changes the displayed menu to the one given in `<menu>`.

# Parameters
* `string menu`: The defName of the SettingsMenuDef you want to display.

# Example
An example use for this is to create multiple pages that the user can scroll through. Each page contains a `Setting.Button` which switches the active menu to the next/previous menu.