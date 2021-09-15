```xml
<Operation Class="XmlExtensions.Boolean.FindMod">
    <mods>
        <li>Some Mod</li>
        <!--As many mods as you want-->
    </mods>
    <packageId>default = false</packageId>
    <logic>default = or</logic>
</Operation>
```
# Description
`XmlExtensions.Boolean.FindMod` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It is equivalent to `XmlExtensions.FindMod`, but returns a boolean with the result instead.

# Parameters
* `List<string> mods`: The mods you want to check.

* `bool packageId = false`: If this is true, then the list of mods will be interpreted as a list of packageIds instead of names.

* `string logic = or`: Can either be `or` or `and`. If this is `or`, then only at least one mod needs to be active. If this is `and`, then every mod needs to be active.
