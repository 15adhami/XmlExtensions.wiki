```xml
<Operation Class="XmlExtensions.Boolean.Not">
    <condition Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean.Something code here-->
    </condition>
</Operation>
```
# Description
`XmlExtensions.Boolean.Not` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if only if at least the conditions evaluates to `false`.

# Parameters
* `XmlExtensions.Boolean condition`: This is the boolean patch operation to be evaluated.

# Example

Look [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.IfStatement#example).