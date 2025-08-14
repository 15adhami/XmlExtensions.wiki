```xml
<Operation Class="XmlExtensions.Conditional">
    <xpath></xpath>
    <caseTrue> 
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseTrue>
    <caseFalse> 
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.Conditional` is an operation that has identical behavior to `PatchOperationConditional`; however, it has improved error reporting and uses XML Extension's syntax of `<caseTrue>/<caseFalse>` instead of `<match>/<nomatch>`, meaning that you do not need to use `PatchOperationSequence`.

# Parameters
* `string xpath`: The xpath whose existence you want to check.

* `XmlContainer caseTrue = null`: If provided, the patches in here will be applied if there is a match.

* `XmlContainer caseFalse = null`: If provided, the patches in here will be applied if there is no match.