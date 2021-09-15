```xml
<Operation Class="XmlExtensions.FindNodeInherited">
    <xpathDef></xpathDef>
    <xpathLocal></xpathLocal>
    <storeIn></storeIn>
    <defaultValue>default = null</defaultValue>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.FindNodeInherited` is a patch operation that first searches for the Def pointed at by `<xpathDef>`, then it will search for the node within the Def that is being pointed at by `<xpathLocal>`. If there is no match found, the operation will begin to search recursively through the ancestors of the Def until it finds a match. Once a match is found, the value in that node will be stored in the variable, and the patches in `<apply>` are run.

The patch operation helps XML mods circumvent the problem that patches can't be run after the inheritance stage. Look at examples.

# Parameters
* `string xpathDef`: The xpath of the Def you want to search. Must point to a single Def.

* `string xpathLocal`: The local xpath of the node you want to search for within the Def. Must point to a single node.

* `string storeIn`: This is name of the variable that the attribute will be stored in.

* `string defaultValue = null`: If provided, then this value will be used for the variable if no matching node is found in the Def or any of its ancestors.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

# Example
In this example, we will print the label and the duration of every AbilityDef, even though some abilities might inherit its duration from a parent Def:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/AbilityDef[label]</xpath>
    <storeIn>DEF</storeIn>
    <apply>
        <Operation Class="XmlExtensions.AggregateValues">
            <valueOperations>
	        <Operation Class="XmlExtensions.CreateVariable">
	            <value>{DEF}/label</value>
	            <fromXml>true</fromXml>
	            <storeIn>label</storeIn>
	        </Operation>
	        <Operation Class="XmlExtensions.FindNodeInherited">
	            <xpathDef>{DEF}</xpathDef>
	            <xpathLocal>verbProperties/range</xpathLocal>
	            <storeIn>range</storeIn>
	        </Operation>
	    </valueOperations>
	    <apply>
		<Operation Class="XmlExtensions.Log">
		    <text>{label}: {range}</text>
		</Operation>
	    </apply>
	</Operation>
    </apply>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/133435799-6e65abb7-fa7b-400c-ac39-dfd3b06d1e60.png)