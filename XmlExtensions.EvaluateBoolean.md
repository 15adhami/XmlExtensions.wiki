```xml
<Operation Class="XmlExtensions.EvaluateBoolean">
    <condition Class="XmlExtensions.Boolean.SomeBooleanOperation">
    </condition>
    <storeIn></storeIn>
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

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

