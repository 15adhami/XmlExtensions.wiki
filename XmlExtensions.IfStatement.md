```xml
<Operation Class="XmlExtensions.IfStatement">
    <condition Class="XmlExtensions.Boolean.Something">
        <!--XmlExtensions.Boolean.Something patch here-->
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
`XmlExtensions.IfStatement` is a patch operation that is meant to imitate the if statement that is standard in most programming languages. It takes a `XmlExtensions.Boolean` as input, and depending what it evaluates to, runs the patches in `caseTrue` or `caseFalse`.

# Parameters
* `XmlExtensions.Boolean condition`: The condition for the if statement. Will only accept one of the patch operations listed under `XmlExtensions.Boolean`. If the condition evaluates `true`, apply the patch operations under `caseTrue`, otherwise apply the operations under `caseFalse`.

* `XmlContainer caseTrue = null`: If `condition` evaluates `true`, all patch operations under this container will be applied.

* `XmlContainer caseFalse = null`: If `condition` evaluates `false`, all patch operations under this container will be applied.

# Example

See [here](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#toggleable-patch).
