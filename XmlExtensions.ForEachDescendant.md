```xml
<Operation Class="XmlExtensions.ForEachDescendant">
    <xpathParent></xpathParent>
    <concreteOnly>default = false</concreteOnly>
    <storeIn>default = DEF</storeIn>
    <prefixLength>default = 2</prefixLength>    
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
Warning: Depending on how its used, this operation may have an impact on loading times.

# Description
`XmlExtensions.ForEachDescendant` is a patch operation that is similar to `XmlExtensions.ForEach`, but recursively loops through all Defs that inherit from a given parent Def.

This operation, allows XML mods to overcome the problem of inheritance and gives an easy and reliable way to loop through all Defs of a specific kind (like all weapons, for example).

# Parameters
* `string xpathParent`: The xpath of the parent node.

ffffdfgddfgfg

* `string storeIn = "DEF"`: This is name of the variable that the prefix of each xpath will be stored in.

* `int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of components of the xpath are stored into `storeIn`. Default value is 2 because that will save the definition itself.

* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop. The first `prefixLength` number of components from the xpath of each node are stored as a string within `storeIn`.

# Example
Written by [Oken](https://steamcommunity.com/id/okendaturret/myworkshopfiles/?appid=294100), this is a patch that loops through every TraderKindDef that sells Hyperweave, and adds stock for an item called Blessedweave with the same customCountRange:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>Defs/TraderKindDef/stockGenerators/li[tradeTag="ExoticMisc"]/customCountRanges/Hyperweave</xpath>
    <storeIn>DEF</storeIn>
    <apply>
        <Operation Class="XmlExtensions.CreateVariable">
            <storeIn>customCountRangeHyperweave</storeIn>
            <value>{DEF}/stockGenerators/li[tradeTag="ExoticMisc"]/customCountRanges/Hyperweave</value>
            <fromXml>true</fromXml>
            <apply>
                <Operation Class="PatchOperationAdd">
                    <xpath>{DEF}/stockGenerators/li[tradeTag="ExoticMisc"]/customCountRanges[Hyperweave]</xpath>
                    <value>
                        <Blessedweave>{customCountRangeHyperweave}</Blessedweave>
                    </value>
                </Operation>
            </apply>
        </Operation>
    </apply>
</Operation>
```


<!---
Here is an example of logging the defName of every AbilityDef:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/AbilityDef/defName</xpath>
    <storeIn>DEF</storeIn>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>{DEF}/race/baseHungerRate</xpath>
	    <value>2</value>
	    <operation>/</operation>
	</Operation>
    </apply>
</Operation>
```
-->
