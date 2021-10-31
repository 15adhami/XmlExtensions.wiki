```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAdd">
    <objPath></objPath>
    <order>default = Append</order>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationAdd` is a patch operation that adds a new object to a list in the DefDatabase. It behaves identically to `PatchOperationAdd`.

# Parameters
* `string objPath`: The `objPatch` pointing to the list you want to add to.

* `Order order = Append`: Can be `Append` or `Prepend`.

# Example
Here is an example of adding a new verb to the Revolver ThingDef directly while in the DefDatabase:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAdd">
    <defType>ThingDef</defType>
    <defName>Revolver</defName>
    <objPath>verbs</objPath>
    <value>
        <li>
            <!--Verb nodes here-->
        </li>
    </value>
</Operation>
```