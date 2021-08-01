XML Extensions includes a few patch operations in order to add control statements. These operations allow the modder to perform operations for every node in an xpath, or to decide whether or not to apply patch based on an if statement. The operations added are listed below:

`XmlExtensions.ForLoop` - Loops an iterator from a lower bound to an upper bound increasing by a given increment, each time applying the given patch operations.

`XmlExtensions.ForEach` - Loops through all the nodes referenced by a given xpath, and applies an operation for each one while giving the modder access to the specific nodes.

`XmlExtensions.IfStatement` - Applies a given patch based on the value returned by a given `PatchOperationBoolean`.  
  <br/>

***
  

# `XmlExtensions.ForEach`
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
## Description
`XmlExtensions.ForEach` is a patch operation that is meant to imitate the foreach loop that is standard in most programming languages. It takes an xpath as input, and for each of the nodes returned by that xpath, it executes an operation while storing the xpath of the definition so the modder may use it.

Every node referenced by an xpath will be iterated through. At each iteration, the xpath is broken into components, by splitting the xpath based on the '/' character. The first `prefixLength` number of components from the xpath are stored as a string within a variable that can be referenced by the modder. The variable is referenced by using the first character of `brackets` followed by the string in `storeIn`, finally followed by the second character of `brackets`. Every occurrence of this variable in the `XmlContainer` `apply` is replaced by the prefix, then the resulting patch operation is applied. This iterates until every node referenced by the xpath has been considered.

## Parameters
* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop, while the variable with the current iterator value. The first `prefixLength` number of components from the xpath are stored as a string within the variable created from `brackets` and `storeIn`.

* `string storeIn = "DEF"`: This is name of the variable that the prefix of each xpath will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `int prefixLength = 2`: At each iteration of the loop, the first `prefixLength` number of components of the xpath are stored into `storeIn`.

## Example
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
  <br/>
  
***  


# `XmlExtensions.IfStatement`
```xml
<Operation Class="XmlExtensions.IfStatement">
	<condition Class="SomePatchOperationBoolean">
                <!--PatchOperationBoolean values here-->
        </condition>
	<caseTrue> 
                <!--Patch operations here-->
	</caseTrue>
        <caseFalse> 
                <!--Patch operations here-->
	</caseFalse>
</Operation>
```
## Description
`XmlExtensions.IfStatement` is a patch operation that is meant to imitate the if statement that is standard in most programming languages. It takes a `PatchOperationBoolean` as input, and depending what it evaluates to, either runs the `XmlContainer` `caseTrue` or `caseFalse`.

## Parameters
* `PatchOperationBoolean condition`: The condition for the if statement. Will only accept one of the patch operations listed as a `PatchOperationBoolean`. If the condition evaluates `true`, apply the patch operations under `caseTrue`, otherwise apply the operations under `caseFalse`.

* `XmlContainer caseTrue = null`: If `condition` evaluates `true`, all patch operations under this container will be applied.

* `XmlContainer caseFalse = null`: If `condition` evaluates `false`, all patch operations under this container will be applied.

## Example


