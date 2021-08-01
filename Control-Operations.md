XML Extensions includes a few patch operations in order to add control statements. These operations allow the modder to perform operations for every node in an xpath, or to decide whether or not to apply patch based on an if statement. The operations added are listed below:

`XmlExtensions.ForLoop` - Loops an iterator from a lower bound to an upper bound increasing by a given increment, each time applying the given patch operations.

`XmlExtensions.ForEach` - Loops through all the nodes referenced by a given xpath, and applies an operation for each one while giving the modder access to the specific nodes.

`XmlExtensions.IfStatement` - Applies a given patch based on the value returned by a given `PatchOperationBoolean`.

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


