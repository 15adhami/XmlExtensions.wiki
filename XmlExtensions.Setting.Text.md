```xml
<Operation Class="XmlExtensions.Setting.Text">
    <text></text>
    <font>default = Small</font>
    <tooltip>default = null</tooltip>
    <maxHeight>default = -1</maxHeight>
</Operation>
```
# Description
`XmlExtensions.Setting.Text` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It simply prints whatever is in `text` to the mod settings window.

The height of this setting depends on `font`. Currently multi-line text doesn't work, you may need to use this setting multiple times to achieve having multiple lines.

# Parameters
* `string text`: This is the string that will be printed to the screen.

* `GameFont font = Small`: Can either be `Tiny` (18px), `Small` (22px), or `Medium` (29px).

* `string tooltip = null`: The tooltip that appears when you hover your mouse over this text.

* `int maxHeight = -1`: The max height the text can take up in pixels. Once it is past this height, it will create a scroll bar. If this is negative, then it will have unbounded height.

# Example


