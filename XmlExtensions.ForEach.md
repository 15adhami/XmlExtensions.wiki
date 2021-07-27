```xml
<Operation Class="XmlExtensions.ForEach">
	<xpath></xpath>
	<storeIn>default = DEF</storeIn>
        <brackets>default = {}</brackets>
        <prefixLength>default = 2</prefixLength>
	<apply> 
                <!--Patch operations here-->
	</apply>
</Operation>
```
# Description
`XmlExtensions.ForEach` is a patch operation that is meant to imitate the foreach loop that is standard in most programming languages. It takes an xpath as input, and for each of the nodes returned by that xpath, it executes an operation while storing the xpath of the definition so the modder may use it.

Every node referenced by an xpath will be iterated through. At each iteration, the xpath is broken in components, by splitting the xpath based on the '/' character. The first `prefixLength` number of components from the xpath are stored as a string within a variable that can be used by the modder. The variable is referenced by using the first character of `brackets` followed by the string in `storeIn`, then finally followed by the second character of `brackets`. Every occurrence of this variable in the `XmlContainer` `apply` is replaced the prefix, then the resulting patch operation is applied. This iterates until every nodes referenced by the xpath has been considered.

# Parameters:
The parameters for `XmlExtensions.ForEach` are as follows:

`XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while storing the prefix of the xpath of the current node in `storeIn`. To reference the prefex that is stored in `storeIn`. you type the first character of `brackets`, followed the the `string` you entered for `storeIn`, followed by the second character in `brackets`. If default arguments are used, the variable will look like "{DEF}".

`string storeIn = "DEF"`: This is the name of the variable that you want to store the prefix of each xpath in.

`string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

`int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of parts of the xpath are stored into `storeIn`.

# Example:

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

