```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath></xpath>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```

# Description
`XmlExtensions.HybridPatch` is a powerful patch operation type that generalizes many of the other patch operations by allowing you to mix-and-match different operations.

When using `XmlExtensions.HybridPatch`, you can decide how to individually merge each node and have additional flexibility when compared to the standard counterparts. This is done by adding attributes to each node to describe your intended behavior. This operation is best understood by looking at a few examples.

`XmlExtensions.HybridPatch` allows you to coalesce multiple patches into a single operation, which reduces line count and the amount of time it takes your patches to run.
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `XmlContainer value`: The XML content to add to the target node(s). Each child node inside `<value>` is processed independently. Each node can be assigned various attributes to describe your intended operation.

## Attributes:

* `Operation`: Determines which operation is applied to the node. Can be selected from the following list:<br>
`Add`: The node will always be added.<br>
`Replace`: The matching node will be replaced with the one given.<br>
`Remove`: The matching node is removed.<br>
`AddOrReplace`: If a matching node is found then it is replaced with the given, otherwise the node is added.<br>
`SafeAdd`: The node is added if there is no match.<br>
`SafeReplace`: If a matching node is found, then the node is replaced with the one given.<br>
`SafeRemove`: If a matching node is found, it is removed.<br>
`Safe`: Safety check from `Safe` operations. If there is no matching node, then the node is added and the children are considered next. If there is a match, then nothing happens and the children are checked next.<br>
If no `Operation` is given, it will default to `Add`.

* `Compare`: Determines how nodes are compared in `Replace`, `Remove`, `SafeAdd`, `SafeReplace`, `SafeRemove`, and `Safe`. Can be selected from the following list:<br>
`Name`: Nodes are compares by their names.<br>
`InnerText`: Nodes are compared by what value they store (useful for `<li>` nodes)<br>
`Both`: Nodes are compared by their names and the value they contain.<br>
If not provided, defaults to `Name`.

* `CheckAttributes`: Determines whether the nodes need to have additionally have matching attributes. 
can be used in the same Operations as `Compare`. Can be `True` or `False`. By default it will be `False`.

* `XPathLocal`: Changes the nodes that are being compared to to one of the children nodes. Can be used in the same Operations as `Compare`. By default, only the immediate node is checked. The input is a local xpath (see examples).

# Example

1. In this example we perform `PatchOperationSafeAdd`, `PatchOperationSafeReplace`, and `PatchOperationSafeRemove` with a single `HybridPatch` call. 
```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath>Defs/SomeDef[defName="nameOfDef"]</xpath>
    <value>
        <nodeA Operation="SafeAdd">10</nodeA> <!--Add nodeA if it does not already exist-->
        <nodeB Operation="SafeReplace">New text</nodeB> <!--Replace nodeB only if it exists-->
        <nodeC Operation="SafeRemove"/> <!--Remove nodeC only if it exists-->
        <listA Operation="Safe"> <!--Add listA node only if it does not exist yet-->
            <li Operation="Add">some text</li> <!--Always add this new li node-->
        </listA>
    </value>
</Operation>
```

2. In this example, we show how to use the `XPathLocal` attribute. In this case, we want to replace the `value` node in a `li` with a particular `label`. We will first add the node `someList` if it does not exist yet. Then we will only add a new `li` node if one does not already exist which contains a `label` node whose inner text is `someLabel`. After making sure only one `li` node exists in the list with the given label, then the corresponding `value` node will be replaced with 4.
```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath>path/to/node</xpath>
    <value>
        <someList Operation="Safe"> <!--add someList if it does not exist yet-->
            <li Operation="Safe" Compare="InnerText" XPathLocal="innerNode1"> <!--Only add new li node if one does not yet exist with label="someLabel"-->
                <label Operation="Safe">someLabel</label> <!--Do not do anything if it exists-->
                <value Operation="Replace">4</value> <!--Replace the value-->
            </li>
        </someList>
        <nodeA Operation="AddOrReplace">30</nodeA> <!--Perform AddOrReplace on nodeA-->
    </value>
</Operation>
```