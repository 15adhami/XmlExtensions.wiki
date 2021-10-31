```xml
<Operation Class="XmlExtensions.DefDatabaseOperationSetReference">
    <objPath1></objPath1>
    <objPath2></objPath2>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationSetReference` is a patch operation that sets any object in the DefDatabase to another object contained in the DefDatabase. This operation is used to get around the fact that you cannot store certain objects, such as entire Defs, into a variable using `DefDatabaseCreateVariable`. See examples for usage.

# Parameters
* `string objPath1`: The `objPath` pointing to the object you want to set the reference of.

* `string objPath2`: The `objPath` pointing to the object you want to refer to.

# Examples
In this example, we will change the product of the Make_Pemmican RecipeDef to instead output Kibble:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationSetReference">
    <objPath1>RecipeDef/[defName="Make_Pemmican"]/products/[thingDef/defName="Pemmican"]/thingDef</objPath1> <!--products uses a custom XML loader-->
    <objPath2>ThingDef/[defName="Kibble"]</objPath2>
</Operation>
```