```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath></xpath>
    <storeIn>default = DEF</storeIn>
    <prefixLength>default = 2</prefixLength>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
Warning: Depending on how its used, this operation may have an impact on loading times. Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) to minimize the impact if needed.

# Description
`XmlExtensions.ForEach` is a patch operation that is meant to imitate the foreach loop that is standard in most programming languages. It takes an xpath as input, and for each of the nodes returned by that xpath, it executes an operation while storing the xpath of the definition so the modder may reference it.

This operation is useful for writing auto-patchers.

Every node referenced by an xpath will be iterated through. At each iteration, the xpath of the current node is broken into components, by splitting the xpath based on the '/' character. The first `prefixLength` number of components from the xpath are stored as a string within a variable that can be referenced. The variable is referenced by surrounding the string in `storeIn` with curly braces. Every occurrence of this variable in the `XmlContainer` `apply` is replaced by the prefix, then the resulting patch operation is applied. This iterates until every node referenced by the xpath has been considered. (See example).

# Parameters
* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop. The first `prefixLength` number of components from the xpath of each node are stored as a string within the variable created from `brackets` and `storeIn`.

* `string storeIn = "DEF"`: This is name of the variable that the prefix of each xpath will be stored in.

* `int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of components of the xpath are stored into `storeIn`. Default value is 2 because that will save the definition itself.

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
Here is an example of logging the defName of every AbilityDef:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>Defs/AbilityDef/defName</xpath>
    <!-- prefixLength defaults to 2 -->
    <storeIn>defPath</storeIn>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>{defPath}/defName</xpath>
	</Operation>
    </apply>
</Operation>
```
An alternative way of doing the same thing:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>Defs/AbilityDef/defName</xpath>
    <prefixLength>3</prefixLength>
    <storeIn>defNamePath</storeIn>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>{defNamePath}</xpath>
	</Operation>
    </apply>
</Operation>
```