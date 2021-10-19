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
Warning: Depending on how its used, this operation may have an impact on loading times. Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) to minimize the impact, if needed.

# Description
`XmlExtensions.ForEachDescendant` is a patch operation that is similar to `XmlExtensions.ForEach`, but recursively loops through all Defs that inherit from a given parent Def.

This operation allows XML mods to overcome the problem of inheritance and gives an easy and reliable way to loop through all Defs of a specific kind (like all weapons, for example).

# Parameters
* `string xpathParent`: The xpath of the parent node.

* `bool concreteOnly = false`: If this is true, only non-Abstract Defs will be iterated. Otherwise, all Defs will be iterated through, including Abstract ones.

* `string storeIn = "DEF"`: This is name of the variable that the prefix of each xpath will be stored in.

* `int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of components of the xpath are stored into `storeIn`. Default value is 2 because that will save the definition itself.

* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop. The first `prefixLength` number of components from the xpath of each node are stored as a string within `storeIn`.

# Example
Here is an example of logging the defName of every weapon:
```xml
<Operation Class="XmlExtensions.ForEachDescendant">
    <xpathParent>/Defs/ThingDef[@Name="BaseWeapon"]</xpathParent>
    <concreteOnly>true</concreteOnly>
    <storeIn>DEF</storeIn>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>{DEF}/defName</xpath>
	</Operation>	
    </apply>
</Operation>
```
