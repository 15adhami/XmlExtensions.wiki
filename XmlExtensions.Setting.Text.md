```xml
<Operation Class="XmlExtensions.Setting.Text">
    <text></text>
    <font>default = Small</font>
</Operation>
```
# Description
`XmlExtensions.Setting.Text` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It simply prints whatever is in `text` to the mod settings window.

# Parameters
* `string text`: This is the string that will be printed to the screen.

* `GameFont font = Small`: Can either be `Tiny` (18px), `Small` (22px), or `Medium` (29px).

# Example


