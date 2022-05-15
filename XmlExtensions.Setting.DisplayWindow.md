```xml
<li Class="XmlExtensions.Setting.DisplayWindow">
    <label></label>
    <size>default = (500,500)</size>
    <menu>default = null</menu>
    <doCloseX>default = true</doCloseX>
    <doCloseButton>default = false</doCloseButton>
    <resizeable>default = false</resizeable>
    <draggable>default = false</draggable>
    <absorbInputAroundWindow>default = true</absorbInputAroundWindow>
    <onlyOneOfTypeAllowed>default = true</onlyOneOfTypeAllowed>
    <settings>
        <!--List of settings here-->
    </settings>
</li>
```
# Description
`XmlExtensions.Setting.DisplayWindow` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a button that displays a popup window when pressed. The popup window will have the properties given. You may either directly give it a list of settings to display within the window, or you may give it a `SettingsMenuDef` to display within it instead.

The default height of this setting, not including any extra spacing, is 30px.

# Parameters
* `string label`: The text that appears on the button.

* `Vector2 size = (500,500)`: The size of the window. This is the actual size of the `UnityEngine.Rect` that your settings will be displayed in, not the full size of the window.

* `string menu = null`: The defName of the menu you want to display within the window. Either supply a defName here, or directly provide a list of settings within `<settings>`.

* `bool doCloseX = true`: Whether or not a small "x" button should appear in the top right corner. (You can still close the window by pressing escape or enter on your keyboard).

* `bool doCloseButton = false`: Whether or not a button with the text "Close" should appear at the bottom of the window.

* `bool resizeable = false`: Whether or not the window is resizeable.

* `bool draggable = false`: Whether or not the window is draggable.

* `bool absorbInputAroundWindow = true`: If this is true, then no mouse clicks will be registered outside of the window.

* `bool onlyOneOfTypeAllowed = false`: Whether or not the user can open two of the same menu by pressing the button again. If `absorbInputAroundWindow` is true, then this parameter doesn't matter since it would be impossible to press the button twice.

* `List<SettingContainer> settings`: The list of settings to display in the window. If you provided a defName in `menu`, you can skip this.

