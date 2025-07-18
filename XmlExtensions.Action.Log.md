```xml
<Operation Class="XmlExtensions.Action.Log">
    <text>default = null</text>
    <warning>default = null</warning>
    <error>default = null</error>
    <key>default = null</key>
</Operation>
```
# Description
`XmlExtensions.Action.Log` is an action that prints to the Log. If all the parameters are null, then it will print the string "XmlExtensions.Log".

# Parameters
* `string text = null`: If provided, this string will be printed to the Log.

* `string warning = null`: If provided, this string will be printed as a warning to the Log.

* `string error = null`: If provided, this string will be printed as an error to the Log.

* `string key = null`: If provided, the value associated with the key will be printed to the Log.

# Example

Adding a button which logs some text when pressed:
```xml
<li Class="XmlExtensions.Setting.Button">
    <label>Log Text</label>
    <actions>
        <li Class="XmlExtensions.Action.Log">
            <text>Some text</text>
        </li>
    </actions>
</li>
```