```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath></xpath>
    <safetyDepth>default = -1</safetyDepth>
    <compare>default = Name</compare>
    <checkAttributes>default = false</checkAttributes>
    <value>
        <!--XmlNodes here-->
    </value>
</Operation>
```

# Description
`XmlExtensions.PatchOperationSafeAddOrReplace` behaves like `PatchOperationAddOrReplace`, but includes the additional safety checks used in `PatchOperationSafeAdd`. It performs a "safe merge": for each node in `<value>`, if an equivalent node already exists in the target node (based on the configured comparison), it will be replaced. If no such node exists, it will be added.

This operation is especially useful when you want to override or inject data into deeply nested structures—like `<statBases>` or `<comps>`—without blindly overwriting existing content.

This operation is included in [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch).
 
# Parameters
* `string xpath`: The xpath of the node you want to add the nodes in `value` to.

* `compare = Name`: Determines how to compare existing nodes against those in `<value>`. Accepts:<br>
Name — compares only the node names.<br>
InnerText — compares only inner text (useful for lists like `<li>` elements).<br>
Both — compares both name and inner text.<br>
Nodes with child elements are always compared by name.<br>

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The maximum depth (relative to the target node) at which to check for existing duplicates.<br>
If negative, checks all descendants.<br>
If 0, only the direct children of the target node are checked.<br>
If positive, checks up to that many levels deep.

* `XmlContainer value`: The XML content to add to the target node(s). Each child node inside `<value>` is processed independently.

# Example
When `safetyDepth` is -1, this operation can be used to recursively "merge" nodes from `value` into nodes from the xpath. An example of this is editing the `<statBases>` of a ThingDef. The following patch will add the `<statBases>` node if it doesn't already exist, and will then perform `PatchOperationAddOrReplace` on all of the children of the provided `<statBases>`:

```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath>/Defs/ThingDef[defName="SomeDef"]</xpath>
    <value>
        <statBases>
            <AccuracyTouch>0.56</AccuracyTouch>
            <AccuracyShort>0.54</AccuracyShort>
            <AccuracyMedium>0.30</AccuracyMedium>
            <AccuracyLong>0.08</AccuracyLong>
            <RangedWeapon_Cooldown>3.50</RangedWeapon_Cooldown>
        </statBases>
    </value>
</Operation>
```

