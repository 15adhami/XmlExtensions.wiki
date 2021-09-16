```xml
<Operation Class="XmlExtensions.ConditionalInherited">
    <xpathDef></xpathDef>
    <xpathLocal></xpathLocal>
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
`XmlExtensions.ConditionalInherited` is a patch operation that will check to see if the Def given by `<xpathDef>` or any of its ancestors contains a node that matches `<xpathLocal>`. It is to be identical to `PatchOperationConditional`, but takes into account inheritance.

# Parameters
* `string xpathDef`: The xpath of the Def you want to check. Must point to a single node.

* `string xpathLocal`: The xpath of the node within the Def you want to check. Must point to a single node.

* `XmlContainer caseTrue = null`: If provided, the patches in here will be applied if there is a match.

* `XmlContainer caseFalse = null`: If provided, the patches in here will be applied if there is no match.

# Example
In this example, we will print to the Log if the `Skip` AbilityDef contains or inherits a `<category>` node:
```xml
<Operation Class="XmlExtensions.ConditionalInherited">
    <xpathDef>Defs/AbilityDef[defName="Skip"]</xpathDef>
    <xpathLocal>category</xpathLocal>
    <caseTrue>
        <Operation Class="XmlExtensions.Log"/>
    </caseTrue>
</Operation>
```