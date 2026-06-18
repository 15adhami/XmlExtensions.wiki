```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath></xpath>
    <value>
        <!--XmlNodes with Operation attributes-->
    </value>
</Operation>
```

# Description
`XmlExtensions.HybridPatch` is a fast and flexible patch operation that generalizes many other operations by allowing you to define mixed behavior for individual nodes — all in one XML operation.

This operation:

* Reduces patch count and improves performance

* Lets you control how each node behaves via inline attributes

* Supports nested logic

Read [How to Use Hybrid Patches](https://github.com/15adhami/XmlExtensions/wiki/Hybrid-Patching) to learn more.
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `XmlContainer value`: The XML content to add to the target node(s). Each child node inside `<value>` is processed independently. Each node can be assigned various attributes to describe your intended operation.

## Attributes:

* `Operation`: Specifies the patch logic to use. Defaults to `Add` if omitted. Can be selected from the following list:<br>
`Add`: Always add the node.<br>
`Replace`: Replace the matching node.<br>
`Remove`: Remove the matching node.<br>
`AddOrReplace`: Replace if found, otherwise add.<br>
`SafeAdd`: Add only if not already present.<br>
`SafeReplace`: Replace only if already present.<br>
`SafeRemove`: Remove only if already present.<br>
`Safe`: If no matching node is found, add it and process children. If it exists, skip this node but process its children.<br>

* `Compare`: Used to control how nodes are matched when using `Replace`, `Remove`, `SafeAdd`, `SafeReplace`, `SafeRemove`, and `Safe`. Can be selected from the following list:<br>
`Name`: Compare based on node name only (default)<br>
`InnerText`: Compare based on the value inside the node.<br>
`Both`: Node name and inner text must both match.<br>

* `CheckAttributes`: Whether attributes must match when comparing. Can be used in the same Operations as `Compare`. Can be `True` or `False`. By default it will be `False`.

* `Condition`: If `True`, the operation will be applied to the node. If `False`, the operation is skipped. Useful for applying operations conditioned on Mod Settings. (See Example).

* `XPathLocal`: Limits comparison scope to a sub-node inside the target. Useful for deep comparisons. Can be used in the same Operations as `Compare`. (see Example 3).

# Example

1. In this example we perform `PatchOperationAdd`, `PatchOperationSafeAdd`, `PatchOperationSafeReplace`, and `PatchOperationSafeRemove` with a single `HybridPatch` call. 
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

2. Using `HybridPatch` it is easy to update an entire Def however you want, with just a single patch. Just point the `xpath` to the Def itself, then define your desired changes in `value`. It is faster to run a single `HybridPatch` than it is to call many individual patch operations, and requires fewer lines of XML code:

```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath>Defs/SomeDef[defName="nameOfDef"]</xpath>
    <value>
        <nodeA Operation="SafeAdd">10</nodeA> <!--Add nodeA if it does not exist-->
        <nodeB Operation="Safe">
            <nodeC Operation="Safe">
                <nodeD Operation="SafeRemove"/> <!--Remove nodeD if it exists-->
            </nodeC>
            <listA Operation="Safe">
                <li Operation="SafeAdd" Compare="InnerText">text</li> <!--Add list element "text" if it does not yet exist-->
            </listA>
        </nodeB>
        <comps Operation="Safe">
            <li Class="CustomCompClass"/> <!--Defaults to always Add CustomComp-->
        </comps>
    </value>
</Operation>
```

3. Using `Condition` to apply a patch based on Mod Settings:
```xml
<Operation Class="XmlExtensions.UseSettings">
    <modId>...</modId>
    <keys>
        <li>CheckboxKey</li>
    </keys>
    <defaultValues>
        <li>false</li>
    </defaultValues>
    <apply>
        <Operation Class="XmlExtensions.HybridPatch">
            <xpath>...</xpath>
            <value>
                <NodeA Condition="{CheckBoxKey}" Operation="...">...</NodeA>
            </value>
        </Operation>
    </apply>
</Operation
```

4. In this example, we show how to use the `XPathLocal` attribute. In this case, we want to replace the `value` node in a `li` with a particular nested `label`. We will first add the node `someList` if it does not exist yet. Then we will only add a new `li` node if one does not already exist which contains a `label` node whose inner text is `someLabel`. After making sure only one `li` node exists in the list with the given label, then the corresponding `value` node will be replaced with 4.
```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath>path/to/node</xpath>
    <value>
        <someList Operation="Safe"> <!--Add someList if it does not exist yet-->
            <li Operation="Safe" Compare="InnerText" XPathLocal="label"> <!--Only Add new li node if one does not yet exist with label="someLabel"-->
                <label Operation="Safe">someLabel</label> <!--Do not do anything to the label-->
                <value Operation="Replace">4</value> <!--Replace the value-->
            </li>
        </someList>
        <nodeA Operation="AddOrReplace">30</nodeA> <!--Perform AddOrReplace on nodeA-->
    </value>
</Operation>
```