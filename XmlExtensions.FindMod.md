```xml
<Operation Class="XmlExtensions.FindMod">
    <mods>
        <li>Some Mod</li>
        <!--As many mods as you want-->
    </mods>
    <packageId>default = false</packageId>
    <logic>default = or</logic>
    <caseTrue> 
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseTrue>
    <caseFalse> 
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.FindMod` is an operation to allow you more flexibility in how you deal with compatibility. You can search for mods by name, or by packageId. In addition, you can choose to match all the mods in the list, or just at least one. You do not need to use `PatchOperationSequence`.

# Parameters
* `List<string> mods`: The mods you want to check.

* `bool packageId = false`: If this is true, then the list of mods will be interpreted as a list of `PackageId`s instead of names.

* `string logic = or`: Can either be `or` or `and`. If this is `or`, then only at least one mod needs to be active. If this is `and`, then every mod needs to be active.

* `XmlContainer caseTrue = null`: If provided, the patches in here will be applied if there is a match.

* `XmlContainer caseFalse = null`: If provided, the patches in here will be applied if there is no match.

# Example
Here's a basic example of using it like vanilla `PatchOperationFindMod`:
```xml
<Operation Class="XmlExtensions.FindMod">
    <mods>
        <li>Royalty</li>
    </mods>
    <caseTrue>
        <Operation Class="SomePatchOperation">
        </Operation>
    </caseTrue>
</Operation>
```