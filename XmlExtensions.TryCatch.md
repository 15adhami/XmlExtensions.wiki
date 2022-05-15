```xml
<Operation Class="XmlExtensions.TryCatch">
    <tryApply>
        <!--Patch operations here-->
    </tryApply>
    <catchApply>
        <!--Patch operations here-->
    </catchApply>
</Operation>
```
# Description
`XmlExtensions.TryCatch` is an operation that is identical to try-catch blocks in standard programming. The patches in `<tryApply>` will be run. As soon as the first patch fails, the error will be caught, and the patches in `<catchApply>` will be run instead.

# Parameters
* `XmlContainer tryApply`: The patches that will be attempted to be run.

* `XmlContainer catchApply`: If an error occurred in `<tryApply>`, then the error will be caught and the patches in this container will be run.

# Example
Here's a basic example of catching an xpath error:
```xml
<Operation Class="XmlExtensions.TryCatch">
    <tryApply>
        <Operation Class="PatchOperationTest">
            <xpath>This/Path/Is/Incorrect</xpath>
        </Operation>
        <!--The rest of these operations won't run-->
    </tryApply>
    <catchApply>
        <Operation Class="XmlExtensions.Log">
            <text>Error caught</text>
        </Operation>
    <catchApply>
</Operation>
```