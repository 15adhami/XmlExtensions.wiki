XML Extensions include a few features to help you speed up your patches. First off, you should be using [Hybrid Patches](https://github.com/15adhami/XmlExtensions/wiki/Hybrid-Patching) as much as possible in order to reduce patch count and xpath lookups. Once you learn the basic syntax, you can use HybridPatch as your primary patch operation for the majority of basic patches — it replaces most of the standard patch operations and reduces your lines of XML code as well.

XML Extensions additionally includes that ability for you to create temporary XML docs in order to reduce the complexity of xpath lookups. This page covers the proper usage of such features. There is an additional tutorial in [Creating a Full Mod: Mood Matters](https://github.com/15adhami/XmlExtensions/wiki/Creating-A-Full-Mod:-Mood-Matters).

# General Tips
Here are some general tips to improve speed:

* Every patch operation that has an `<xpath>` parameter also has an additional parameter called `<selectSingleNode>` which, when `true`, restricts the XPath lookup to end as soon as it finds the first node.
* Use a HybridPatch whenever you are applying more than one patch to the same Def.
* Use SetScope if HybridPatch does not support all the operations you need to apply.
* In general, it is probably a good idea to load all of your SlateDef's into a custom XML document so you can instantly access them whenever they are needed; essentially removing all overhead from the use of SlateDefs.
* If you are running many patch operations on your menu, you might want to temporarily move your entire menu into a separate document.
* All the operations that consider inheritance, such as `ForEachDescendant` and `FindNodeInherited`, are slower than their standard counterparts.

# XML Documents

If your mod is running many complex patches by using operations such as `ForEachLoop`, then it may be possible that your mod's patches are running slowly. This is because of all the XML lookups that need to be done. XML Extensions includes a few operations to help you reduce the amount of XML lookups to greatly increase the speed of your patches.

Most mods will not have to worry about this, since patching is already very fast. If you want help optimizing your patches, join the XML Extensions discord.

## Basic Usage
By using `XmlExtensions.CreateDocument`, you can temporarily create a new XML document to run your patches in. Let's look at an example, assume that we are running the following patches:
```xml
<Operation Class="XmlExtensions.Log">
    <xpath>Defs/ThingDef[defName="SomeDef"]/nodeA</xpath>
</Operation>
<Operation Class="XmlExtensions.Log">
    <xpath>Defs/ThingDef[defName="SomeDef"]/nodeB</xpath>
</Operation>
<Operation Class="XmlExtensions.Log">
    <xpath>Defs/ThingDef[defName="SomeDef"]/nodeC</xpath>
</Operation>
```
So you can see that we are Logging three children of the same Def. This is slow because RimWorld needs to search through all the Defs in the game to find the correct ThingDef, every single time the Log operation is run. What we can do instead is search for the Def one time, and then apply any patches to that Def. To do this, we first need to create a new XML document that contains our ThingDef:
```xml
<Operation Class="XmlExtensions.CreateDocument">
    <docName>ExampleDoc</docName>
    <xpath>Defs/ThingDef[defName="SomeDef"]</xpath>
</Operation>
```
This operation will create a new XML document whose root node is `<ExampleDoc>`, instead of the usual `<Defs>` root node. All the nodes pointed to by the xpath (in this case only the ThingDef we care about), will be added as children to the root node of the document. Now we can apply our patches to this document, and later use `XmlExtensions.MergeDocument` to merge the changes back into the main game document. To apply a patch operation on a different document, you just need to use the `<xmlDoc>` node that every patch operation added by XML Extensions has:
```xml
<Operation Class="XmlExtensions.Log">
    <xmlDoc>ExampleDoc</xmlDoc>
    <xpath>ExampleDoc/ThingDef[defName="SomeDef"]/nodeA</xpath>
</Operation>
```
Only patch operations added by XML Extensions support the `<xmlDoc>` tag. Use `ApplyInDocument` if you need to apply third-party or base RimWorld patch operations. The overall patch should like this:
```xml
<Operation Class="XmlExtensions.CreateDocument">
    <docName>ExampleDoc</docName>
    <xpath>Defs/ThingDef[defName="SomeDef"]</xpath>
</Operation>
<Operation Class="XmlExtensions.Log">
    <xmlDoc>ExampleDoc</xmlDoc>
    <xpath>ExampleDoc/ThingDef[defName="SomeDef"]/nodeA</xpath>
</Operation>
<Operation Class="XmlExtensions.Log">
    <xmlDoc>ExampleDoc</xmlDoc>
    <xpath>ExampleDoc/ThingDef[defName="SomeDef"]/nodeB</xpath>
</Operation>
<Operation Class="XmlExtensions.Log">
    <xmlDoc>ExampleDoc</xmlDoc>
    <xpath>ExampleDoc/ThingDef[defName="SomeDef"]/nodeC</xpath>
</Operation>
<Operation Class="XmlExtensions.MergeDocument">
    <docName>ExampleDoc</docName>
</Operation>
```
It is important that you take advantage of custom XML documents properly. If used correctly, it is possible to make your mod's patches run anywhere from 3-5x faster! 

## More Examples

There is a lot versality in how you use custom XML documents. For example, you can quickly load data from many different documents within an `XmlExtensions.AggregateValues`:
```xml
<Operation Class="XmlExtensions.AggregateValues">
    <valueOperations>
        <Operation Class="XmlExtensions.CreateVariable">
            <xmlDoc>Doc1</xmlDoc>
            <value>Doc1/ThingDef/nodeA</value>
            <fromXml>true</fromXml>
            <storeIn>val1</storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <xmlDoc>Doc2</xmlDoc>
            <value>Doc2/ThingDef/nodeB</value>
            <fromXml>true</fromXml>
            <storeIn>val2</storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <xmlDoc>Doc3</xmlDoc>
            <value>Doc3/ThingDef/nodeC</value>
            <fromXml>true</fromXml>
            <storeIn>val3</storeIn>
        </Operation>
    </valueOperations>
    <apply>
        <!--Operations here-->
    </apply>
</Operation>
```

However, if you put the `<xmlDoc>` node in the parent operation, then it will automatically apply to all operations within it, unless you override it with a different one:

```xml
<Operation Class="XmlExtensions.AggregateValues">
    <xmlDoc>Doc1</xmlDoc>
    <valueOperations>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>Doc1/ThingDef/nodeA</value> <!--Will automatically use Doc1-->
            <fromXml>true</fromXml>
            <storeIn>val1</storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>Doc2/ThingDef/nodeB</value>
            <fromXml>true</fromXml>
            <storeIn>val2</storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <xmlDoc>Doc2</xmlDoc> <!--Overriding to Doc2-->
            <value>Doc3/ThingDef/nodeC</value>
            <fromXml>true</fromXml>
            <storeIn>val3</storeIn>
        </Operation>
    </valueOperations>
    <apply>
        <!--Operations here, same rules apply-->
    </apply>
</Operation>
```
