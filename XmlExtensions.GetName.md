```xml
<Operation Class="XmlExtensions.GetName">
    <xpath></xpath>
    <storeIn></storeIn>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.GetName` is a patch operation that finds the name of the node pointed to by an xpath, and stores it into a variable. Useful for the "dictionary" node types (see example).

# Parameters
* `string xpath`: The xpath of the node you want to get the attribute of. Must point to a single node.

* `string storeIn`: This is name of the variable that the attribute will be stored in.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

# Example
Here is an example of printing the defName of every animal that spawns in a tropical rainforest:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/BiomeDef[defName="TropicalRainforest"]/wildAnimals/*</xpath>
    <prefixLength>4</prefixLength>
    <storeIn>path</storeIn>
    <apply>
        <Operation Class="XmlExtensions.GetName">
	    <xpath>{path}</xpath>
	    <storeIn>name</storeIn>
	    <apply>
		<Operation Class="XmlExtensions.Log">
		    <text>{name}</text>
		</Operation>
	    </apply>
	</Operation>					
    </apply>
</Operation>
```

![image](https://user-images.githubusercontent.com/35755361/133529907-5821dcf9-8a12-4d8c-9cb9-e04075d71aea.png)