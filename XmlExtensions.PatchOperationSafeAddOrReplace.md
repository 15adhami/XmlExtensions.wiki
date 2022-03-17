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
`XmlExtensions.PatchOperationSafeAddOrReplace` is a patch operation that does the same thing as `PatchOperationAddOrReplace`, but also has the same safety checks from `PatchOperationSafeAdd`. It can be used as a way to "merge" the nodes from `value` into the nodes pointed to by the xpath (see example).
 
# Parameters
* `string xpath`: The xpath of the nodes you want to add or replace the nodes in `value` to.

* `compare = Name`: Defines how the patch operation determines when two nodes are equal. Can be set to `Name`, `InnerText`, or `Both`. Nodes with children only have their names compared. If set to `Name`, then only the name of the nodes are compared. If set to `InnerText`, then only the inner text contained in the nodes must be equal (can be useful when used on a list, since every node has the name `li`). When set to `Both`, then both the name and the inner text of the nodes must be the same.

* `bool checkAttributes = false`: If set to `true`, then the nodes must have matching attributes in addition to satisfying the condition defined by `compare`.

* `int safetyDepth = -1`: The recursive depth of the safety checks. If this is negative, then it will apply the safety check to all sub-children.

* `XmlContainer value`: The nodes that will be added to the nodes satisfying `xpath`. If there is more than one node in here, then it will apply the patch operation separately to each one.

# Example
When `safetyDepth` is -1, this operation can be used to recursively "merge" nodes from `value` into nodes from the xpath. An example of this is editing the `<statBases>` of a ThingDef. The following patch will add the `<statBases>` node if it doesn't already exist, and will then perform `PatchOperationAddOrReplace` on all of the children of the provided `<statBases>`:

```xml
<Operation Class="XmlExtensions.PatchOperationSafeAddOrReplace">
    <xpath>/Defs/ThingDef[defName="VWE_SawedOffShotgun"]/statBases</xpath>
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

