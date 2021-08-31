```xml
<Operation Class="XmlExtensions.EvaluateBoolean">
    <condition Class="XmlExtensions.Boolean.SomeBooleanOperation">
    </condition>
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.EvaluateBoolean` is a patch operation that evaluates a boolean formula, and stores the result into a variable defined by `storeIn`.

# Parameters
* `XmlExtensions.Boolean condition`: The boolean operation that will be evaluated.

* `string storeIn`: This is name of the variable that the final value will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

# Example

