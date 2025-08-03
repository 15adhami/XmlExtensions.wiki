# Overview of Hybrid Patching
[XmlExtensions.HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch) is a powerful and general Patch Operation which is faster, and more flexible, than standard Patch Operations. It is recommended to use this one over standard operations if possible, as it reduces your lines of XML code while also reducing the impact your mod has on loading times.

There are many uses for this operation, but this page will cover a few important examples that will teach the main principles of how to use `HybridPatch`.

# Basic Example: Combining Patches
The most basic use of this operation is to combine multiple patch operations which are operating on the same node(s). For example, let's say we want to modify the following Def:
```xml
<!-- Our base Def we want to edit -->
<SomeDef>
    <defName>someDef</defName>
    <category>category1</category> <!-- Want to change to category2 -->
    <statBases>
        <SomeStat>10</SomeStat> <!-- Want to replace this with 20 -->
        <!-- Want to add <AnotherStat> with value of 15 if it does not exist -->
        <!-- Other stats may be here -->
    </statBases>
    <comps> <!-- Assume that this may or may not exist -->
        <!-- Want to add a CustomComp -->
    </comps>
    <nodeC>5</nodeC> <!-- Want to remove nodeC if it exists -->
</SomeDef>
```
In this case, we want to change the `category`, replace the value of `SomeStat`, and add `AnotherStat` if it does not exist. We also want to add a comp called `CustomComp` with extra nodes within it; but we do not know if the `comps` node exists in the first place. Finally, we want to remove the node `nodeC`, but it may or may not exist. Let’s look at the target result we’re aiming for:
```xml
<!-- Our target Def we want to end up with -->
<SomeDef>
    <defName>someDef</defName>
    <category>category2</category> <!-- This is now category2 -->
    <statBases>
        <SomeStat>20</SomeStat> <!-- This is now 20 -->
        <AnotherStat>15</AnotherStat> <!-- This was added if it not already there -->
        <!-- Other stats are still here -->
    </statBases>
    <comps> <!-- Added comps node if it was not here already -->
        <li Class="CustomComp"> <!-- CustomComp is added -->
            <nodeA>2</nodeA> <!-- CustomComp child nodes are added -->
            <nodeB>3</nodeB>
        </li>
    </comps>
    <!-- nodeC is removed -->
</SomeDef>
```
To achieve this patch, we will need to apply a series of operations:
```xml
<!-- Replace the category -->
<Operation Class="PatchOperationReplace">
    <xpath>Defs/SomeDef[defName="someDef"]/category</xpath>
    <value>
        <category>category2</category>
    </value>
</Operation>

<!-- Replace SomeStat -->
<Operation Class="PatchOperationReplace">
    <xpath>Defs/SomeDef[defName="someDef"]/statBases/SomeStat</xpath>
    <value>
        <SomeStat>20</SomeStat>
    </value>
</Operation>

<!-- Add AnotherStat if it does not exist -->
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/SomeDef[defName="someDef"]/statBases</xpath>
    <value>
        <AnotherStat>15</AnotherStat>
    </value>
</Operation>

<!-- Add comps if it does not exist yet, then add the CustomComp along with its children -->
<Operation Class="XmlExtensions.PatchOperationSafeAdd">
    <xpath>Defs/SomeDef[defName="someDef"]</xpath>
    <safetyDepth>1</safetyDepth> <!-- We only want to conditionally add the first layer of nodes (comps) -->
    <value>
        <comps> <!-- Add if it does not exist -->
            <li Class="CustomComp"> <!-- Always add these -->
                <nodeA>2</nodeA>
                <nodeB>3</nodeB>
            </li>
        </comps>
    </value>
</Operation>

<!-- Remove nodeC if it exists -->
<Operation Class="XmlExtensions.PatchOperationSafeRemove">
    <xpath>Defs/SomeDef[defName="someDef"]/nodeC</xpath>
</Operation>
```

This patch required 5 operations, which means it requires 5 xpath lookups. We can reduce the line count and the number of xml lookups to just a single one. For each node in the Def we want to edit, we add the attribute of the corresponding Operation:
```xml
<Operation Class="XmlExtensions.HybridPatch">
    <xpath>Defs/SomeDef[defName="someDef"]</xpath> <!-- Target the parent node (the Def in this case) -->
    <value>
        <category Operation="Replace">category2</category> <!-- Replace the category -->
        <statBases Operation="Safe"> <!-- Add statBases if it does not exists, then operate on child nodes -->
            <SomeStat Operation="Replace">20</SomeStat> <!-- Replace SomeStat -->
            <AnotherStat Operation="SafeAdd">15</AnotherStat> <!-- Add AnotherStat if it does not exist -->
        </statBases>
        <comps Operation="Safe"> <!-- Add comps if it does not exist -->
            <li Class="CustomComp" Operation="Add"> <!-- Always add CustomComp and children -->
                <nodeA>2</nodeA> <!-- These will always be added -->
                <nodeB>3</nodeB>
            </li>
        </comps>
        <nodeC Operation="SafeRemove"/> <!-- Remove nodeC if it exists -->
    </value>
</Operation>
```
This operation is shorter and easier to read, and will be faster because there are fewer xpath lookups. 

## Understanding Safe vs SafeAdd/AddOrReplace Operations
It is important to understand what exactly "Safe" does, and when to use it versus when to use the other operations. In summary, if you want to use more operations within a node, then we must use "Safe". All the other operations do not recurse deeper into the nesting, and simply end after performing the operation.<br>
Let's look at the above example again, but with exchanging "Safe" in `statBases` with different Operations. We already know the outcome of using "Safe", so lets look at what happens if we instead did "SafeAdd":
```xml
...
<!-- Will apply this operation instead now: -->
<statBases Operation="SafeAdd">
    <SomeStat Operation="Replace">20</SomeStat>
    <AnotherStat Operation="Replace">15</AnotherStat>
</statBases>
...
```
Since we are not using "Safe", after applying the "SafeAdd" on the `<statBases>` node, the operation will add all children nodes directly, resulting in:
```xml
<SomeDef>
    ...
    <statBases> <!-- Because the statBases node was already there, nothing happens and we do not go deeper -->
        <SomeStat>10</SomeStat> <!-- This is still 10 -->
        <!-- AnotherStat was not added, since no recursion happened -->
        <!-- Any other stats are still here -->
    </statBases>
    ...
</SomeDef>
```
Now, let's look at what happens when try a few possible different Operations:
```xml
<!-- Outcome of Safe -->
<statBases> <!-- Because the statBases node was already there, we recurse -->
    <SomeStat>20</SomeStat>       <!-- This is now 20 -->
    <AnotherStat>15</AnotherStat> <!-- AnotherStat was added -->
    <!-- Any other stats are still here -->
</statBases>

<!-- Outcome of SafeAdd -->
<statBases> <!-- Because the statBases node was already there, nothing happens and we do not go deeper -->
    <SomeStat>10</SomeStat> <!-- This is still 10 -->
    <!-- AnotherStat was not added, since no recursion happened -->
    <!-- Any other stats are still here -->
</statBases>

<!-- Outcome of AddOrReplace -->
<statBases> <!-- Whether or not the statBases node is there, we always add/replace it with node we gave it (the entire thing) -->
    <SomeStat Operation="Replace">20</SomeStat>       <!-- The entire node (including all attributes) is replaced -->
    <AnotherStat Operation="Replace">15</AnotherStat> <!-- The entire node (including all attributes) is replaced -->
    <!-- Any other stats that were here originally are gone, since we replace the entire <statBases> node -->
</statBases>

<!-- Outcome of SafeReplace -->
<statBases> <!-- If the statBases node is there, we replace it with node we gave it (the entire thing) -->
    <SomeStat Operation="Replace">20</SomeStat>       <!-- The entire node (including all attributes) is replaced -->
    <AnotherStat Operation="Replace">15</AnotherStat> <!-- The entire node (including all attributes) is replaced -->
    <!-- Any other stats that were here originally are gone, since we replace the entire <statBases> node -->
</statBases>
```
So if you want to perform additional Operations on the child nodes, use "Safe". In the case of the `CustomComp`, we used "Add" because we did not want to do any additional operations on the children of "CustomComp", we always wanted to add `nodeA` and `nodeB`; and so we did not give those nodes any Operations.

Once you learn the basic syntax, you can use HybridPatch as your primary patch operation for the majority of basic patches — it replaces most of the standard patch operations and reduces your lines of XML code as well. It is always worth using HybridPatch over regular operations if you are performing at least 2 operations on the same Def. Additionally, you can write more advanced patches that cannot be done with any combination of regular patches (with `XPathLocal` parameter, for example)