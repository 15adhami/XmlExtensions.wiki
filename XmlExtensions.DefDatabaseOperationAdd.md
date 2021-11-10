```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAdd">
    <objPath></objPath>
    <order>default = Append</order>
    <objPath2>default = null</objPath2>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationAdd` is a patch operation that adds a new object to a list in the DefDatabase. It behaves identically to `PatchOperationAdd`.

# Parameters
* `string objPath`: The `objPath` pointing to the list you want to add to.

* `Order order = Append`: Can be `Append` or `Prepend`.

* `string objPath2`: The `objPath` pointing to the objects you want to Add. Either provide this or `value`. (Can be used to Add an existing Def to the products of a RecipeDef, for example)

* `XmlContainer value`: The objects you want to Add. Either provide this or `objPath2`.

# Example
Here is an example of adding a new verb to the Revolver ThingDef directly while in the DefDatabase:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAdd">
    <objPath>ThingDef/[defName="Revolver"]/verbs</objPath>
    <value>
        <li>
            <!--Verb nodes here-->
        </li>
    </value>
</Operation>
```