```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <objPath></objPath>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseLog` is a patch operation that simply prints an object in the DefDatabase. The object must contain a `.ToString()` method for it to work.

# Parameters
* `string objPath`: The `objPath` pointing to the objects you want to print.