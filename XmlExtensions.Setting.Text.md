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

The height of this setting depends on `font`. Currently multi-line text doesn't work, you may need to use this setting multiple times to achieve having multiple lines.

# Parameters
* `string text`: This is the string that will be printed to the screen.

* `GameFont font = Small`: Can either be `Tiny` (18px), `Small` (22px), or `Medium` (29px).

* `string anchor = Left`: The alignment of the text. Can be Left, Middle, or Right.

* `string tooltip = null`: The tooltip that appears when you hover your mouse over this text.

# Example

Read "How to Create Mod Settings"
