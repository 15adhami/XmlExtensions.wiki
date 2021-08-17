```xml
<Operation Class="XmlExtensions.Setting.ScrollView">
    <height>default = 72</height>
    <settings>
        <li Class="XmlExtensions.Setting.SomeSetting">
        </li>
    </settings>
</Operation>
```
# Description
`XmlExtensions.Setting.ScrollView` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It will create a scrolling view with the given height, and draw all the given settings within that view.

# Parameters
* `int height = 72`: The height of the ScrollView in pixels.

* `List<XmlExtensions.Setting> settings`: The list of settings that will be displayed in the ScrollView.

# Example

Read "How to Create Mod Settings"
