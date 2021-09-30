```xml
<Operation Class="XmlExtensions.Boolean.Or">
    <conditions>
        <li Class="XmlExtensions.Boolean.Something">
            <!--XmlExtensions.Boolean code here-->
        </li>
        <li Class="XmlExtensions.Boolean.Something">
            <!--XmlExtensions.Boolean code here-->
        </li>
    </conditions>
</Operation>
```
# Description
`XmlExtensions.Boolean.Or` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if any of the conditions evaluate `true`.

# Parameters
* `List<XmlExtensions.Boolean> conditions`: The list of conditions to be evaluated.

# Example
Look [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.IfStatement#example).

