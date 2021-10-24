```xml
<Operation Class="XmlExtensions.Log">
    <text>default = null</text>
    <warning>default = null</warning>
    <error>default = null</error>
    <xpath>default = null</xpath>
</Operation>
```
# Description
`XmlExtensions.Log` is a patch operation that simply prints to the Log. If all the parameters are null, then it will print the string "XmlExtensions.Log".

# Parameters
* `string text = null`: If provided, this string will be printed to the Log.

* `string warning = null`: If provided, this string will be printed as a warning to the Log.

* `string error = null`: If provided, this string will be printed as an error to the Log.

* `string xpath = null`: If provided, all the nodes this xpath is pointing to will be printed to the Log.

# Example
The most common use for this operation will simply be to print to the Log for debugging and testing purposes. It can be done quickly by typing one line:
```xml
<Operation Class="XmlExtensions.Log"/>
```
Another possible use is to give an error message if an incompatible mod is detected.

