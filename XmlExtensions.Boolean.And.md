```xml
<Operation Class="XmlExtensions.Boolean.And">
    <condition1 Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean code here-->
    </condition1>
    <condition2 Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean code here-->
    </condition2>
</Operation>
```
# Description
`XmlExtensions.Boolean.And` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if only if both of the conditions evaluate `true`.

# Parameters
* `XmlExtensions.Boolean condition1`: This is the first boolean patch operation to be evaluated.

* `XmlExtensions.Boolean condition2`: This is the second boolean patch operation to be evaluated. If both returned `true`. then this operation will return `true`, otherwise it will return `false`.

# Example
Look [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.IfStatement#example).

