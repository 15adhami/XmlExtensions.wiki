```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName></patchName>
    <arguments>
        <li>argument1</li>
        <!--As many arguments as there are parameters-->
    </arguments>
</Operation>
```
# Description
`XmlExtensions.ApplyPatch` is a patch operation that allows you to call any PatchDef, using the arguments listed.
 
# Parameters
* `string patchName`: The `Name` attribute of the PatchDef you want to call.

* `List<string> arguments`: The list of arguments for the parameters in the PatchDef. The sizes of both lists must match for it to work properly.

