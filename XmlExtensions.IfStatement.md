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
# Description
`XmlExtensions.IfStatement` is a patch operation that is meant to imitate the if statement that is standard in most programming languages. It takes a `PatchOperationBoolean` as input, and depending what it evaluates to, either runs the `XmlContainer` `caseTrue` or `caseFalse`.

# Parameters
* `PatchOperationBoolean condition`: The condition for the if statement. Will only accept one of the patch operations listed as a `PatchOperationBoolean`. If the condition evaluates `true`, apply the patch operations under `caseTrue`, otherwise apply the operations under `caseFalse`.

* `XmlContainer caseTrue = null`: If `condition` evaluates `true`, all patch operations under this container will be applied.

* `XmlContainer caseFalse = null`: If `condition` evaluates `false`, all patch operations under this container will be applied.

# Example


