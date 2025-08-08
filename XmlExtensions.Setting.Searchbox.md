```xml
<li Class="XmlExtensions.Setting.Searchbox">
    <searchLabels>default = true</searchLabels>
    <searchTooltips>default = true</searchTooltips>
    <searchTexts>default = true</searchTexts>
    <showCount>default = true</showCount>
    <hightlightColor>default = (255, 255, 255)</hightlightColor>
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

# Example
