```xml
<li Class="XmlExtensions.Setting.Searchbox">
    <searchLabels>default = true</searchLabels>
    <searchTooltips>default = true</searchTooltips>
    <searchTexts>default = true</searchTexts>
    <showCount>default = true</showCount>
    <highlightColor>default = (255, 255, 255)</highlightColor>
    <highlightThickness>default = 2</highlightThickness>
    <animate>default = false</animate>
</li>
```
# Description
`XmlExtensions.Setting.Searchbox` is a setting that is meant to only be used in [SettingsMenuDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). It creates a searchbox which allows the user to search and highlight settings based on a search term. Applies after translation takes place.

The default height of this setting, not including any extra spacing, is 22px.

# Parameters
* `bool searchLabels = true`: If `true`, then the searchbox will search all `<label>` nodes.

* `bool searchTooltips = true`: If `true`, then the searchbox will search all `<tooltip>` nodes.

* `bool searchTexts = true`: If `true`, then the searchbox will search all `<text>` nodes.

* `bool showCount = true`: If `true`, the number of results will be displayed.

* `Color highlightColor = (255, 255, 255)`: The color of the highlight.

* `int highlightThickness = 2`: The thickness of the highlight border.

* `bool animate = false`: If `true`, then the highlight will be animated.

# Example
The searchbox will search any nested settings, and highlight the locations of settings contained in tabs in TabViews, CollapsibleSettings, ScrollViews, etc:
![image](https://github.com/user-attachments/assets/10d3cef6-cd0c-48c6-a3de-18f2023bf102)
