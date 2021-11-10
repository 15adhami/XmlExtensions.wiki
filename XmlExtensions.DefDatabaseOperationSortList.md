```xml
<Operation Class="XmlExtensions.DefDatabaseOperationSortList">
    <objPath></objPath>
    <objPathLocal>default = null</objPathLocal>
    <nonNumeric>default = false</nonNumeric>
    <reverse>default = false</reverse>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationSortList` is a patch operation that sorts any list in the DefDatabase.
 
# Parameters
* `string objPath`: The objPath of the list(s) you want to sort.

* `string objPathLocal = null`: This is the objPath that will be checked within each of the objects in the list. If you are sorting a direct list of values rather than a list of objects, then leave this blank.

* `bool nonNumeric = false`: If this is true, then the values will be interpreted as strings and will be sorted in dictionary order instead.

* `bool reverse = false`: If this is true, the list will be sorted in descending order instead of ascending.