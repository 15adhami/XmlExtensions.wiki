```xml
<Operation Class="XmlExtensions.Action.Log">
    <text>default = null</text>
    <warning>default = null</warning>
    <error>default = null</error>
    <xpath>default = null</xpath>
</Operation>
```
# Description
`XmlExtensions.Action.Log` is an action that prints to the Log. If all the parameters are null, then it will print the string "XmlExtensions.Log".

# Parameters
* `string text = null`: If provided, this string will be printed to the Log.

* `string warning = null`: If provided, this string will be printed as a warning to the Log.

* `string error = null`: If provided, this string will be printed as an error to the Log.

* `string xpath = null`: If provided, all the nodes this xpath is pointing to will be printed to the Log.

