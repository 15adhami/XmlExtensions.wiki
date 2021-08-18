```xml
<Operation Class="XmlExtensions.Setting.Text">
    <text></text>
    <font>default = Small</font>
    <anchor>default = Left</anchor>
    <tooltip>default = null</tooltip>
</Operation>
```
# Description
`XmlExtensions.Setting.Text` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It simply prints whatever is in `text` to the mod settings window.

The height of this setting depends on `font` and how many lines the text will be. There is a spacing of 3 pixels in between each line.

# Parameters
* `string text`: This is the string that will be printed to the screen.

* `GameFont font = Small`: Can either be `Tiny` (18px), `Small` (22px), or `Medium` (29px).

* `string anchor = Left`: The alignment of the text. Can be Left, Middle, or Right.

* `string tooltip = null`: The tooltip that appears when you hover your mouse over this text.

# Example

Read "How to Create Mod Settings"
