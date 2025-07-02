```xml
<Operation Class="XmlExtensions.PatchOperationSortList">
    <xpath></xpath>
    <xpathLocal>default = null</xpathLocal>
    <nonNumeric>default = false</nonNumeric>
    <reverse>default = false</reverse>
</Operation>
```
# Description
`XmlExtensions.PatchOperationSortList` is a patch operation that sorts any list in XML.

A possible use for this patch operation is to sort a list of settings in your settings menu after you have dynamically added them.
 
# Parameters
* `string xpath`: The xpath of the list(s) you want to sort.

* `string xpathLocal = null`: This is the xpath that will be checked within each `<li>` nodes of the list. If you are sorting a direct list of values rather than a list of nodes, then leave this blank.

* `bool nonNumeric = false`: If this is true, then the values will be interpreted as strings and will be sorted in dictionary order instead.

* `bool reverse = false`: If this is true, the list will be sorted in descending order instead of ascending.

# Example
1. Here is an example of sorting a list of numbers:
```xml
<Operation Class="XmlExtensions.PatchOperationSortList">
    <xpath>Defs/ThingDef[defName="someDef"]/someList</xpath>
</Operation>
```
If the list of numbers was originally:
```xml
<someList>
    <li>3</li>
    <li>1</li>
    <li>2</li>
</someList>
```
It will now be:
```xml
<someList>
    <li>1</li>
    <li>2</li>
    <li>3</li>
</someList>
```
2. It is possible to sort lists that aren't just a direct list of values as well. Assume we want to sort the following list of nodes by the  `<value>` node in each of the `<nodeA>` nodes:
```xml
<list>
    <li>
        <nodeA>
            <value>2</value>
        </nodeA>
        <nodeB>someValue</nodeB>
    </li>
    <li>
        <nodeA>
            <value>3</value>
        </nodeA>
        <nodeB>someValue</nodeB>
    </li>
    <li>
        <nodeA>
            <value>1</value>
        </nodeA>
        <nodeB>someValue</nodeB>
    </li>
</list>
```
This can be done by using this patch:
```xml
<Operation Class="XmlExtensions.PatchOperationSortList">
    <xpath>Defs/ThingDef[defName="someDef"]/list</xpath> <!--xpath to list here-->
    <xpathLocal>nodeA/value</xpathLocal> <!--Within each <li>, use the <value> node in <nodeA> for comparison-->
</Operation>
```