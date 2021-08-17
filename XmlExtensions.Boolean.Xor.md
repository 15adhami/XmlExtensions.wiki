```xml
<Operation Class="XmlExtensions.Boolean.Xor">
    <condition1 Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean code here-->
    </condition1>
    <condition2 Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean code here-->
    </condition2>
</Operation>
```
# Description
`XmlExtensions.Boolean.Or` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if only if exactly one of the conditions evaluates to `true`.

# Parameters
* `XmlExtensions.Boolean condition1`: This is the first boolean patch operation to be evaluated.

* `XmlExtensions.Boolean condition2`: This is the second boolean patch operation to be evaluated. If at exactly one condition returned `true`, then this operation will also return `true`; otherwise it will return `false`.

# Example

Look [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.IfStatement#example).
