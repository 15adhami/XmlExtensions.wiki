```xml
<Operation Class="XmlExtensions.CreateVariable">
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <value></value>
    <value2>default = ""</value2>
    <fromXml>default = false</fromXml>
    <fromXml2>default = false</fromXml2>
    <operation>default = ""</operation>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.CreateVariable` is a patch operation that is meant to allow the modder to reference some data, potentially apply a mathematical operation to it, then store it into a variable to use later. This operation can also be used to simply apply a mathematical operation between any two values. This contrasts with `XmlExtensions.PatchOperationMath` because in that operation one of the two inputs to the mathematical operation must the xpath of the node you are trying to edit.

The string that is stored in `value` will be placed into the variable defined by `storeIn` and `brackets`. If `fromXml = true`, then `value` will be interpreted as an xpath to an `XmlNode`, and the value stored in there will be used instead. If `value2` is also given, then the mathematical operation given by `operation` will be applied to both values and stored in the variable. Finally, all occurrences of the variable in the `XmlContainer` `apply` will be replaced by the value the operation returned, and then every patch operation in `apply` is run. 

# Parameters
* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while the variable with the current iterator value. The first `prefixLength` number of components from the xpath are stored as a string within the variable created from `brackets` and `storeIn`.

* `string storeIn = "DEF"`: This is name of the variable that the prefix of each xpath will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of components of the xpath are stored into `storeIn`.

# Example
Here is an example of halving the hunger rate of every herbivorous animal in the game:
```xml
<Operation Class="XmlExtensions.ForEach">
	<xpath>/Defs/ThingDef/race[foodType="VegetarianRoughAnimal"]</xpath>
	<storeIn>DEF</storeIn>
	<apply> 
		<Operation Class="XmlExtensions.PatchOperationMath">
			<xpath>{DEF}/race/baseHungerRate</xpath>
			<value>2</value>
			<operation>/</operation>
		</Operation>
	</apply>
</Operation>
```

