```xml
<Operation Class="XmlExtensions.Boolean.HasModBeenUsed">
    <modId></modId>
</Operation>
```
# Description
`XmlExtensions.Boolean.HasModBeenUsed` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It returns `true` if the mod with the given modId has been loaded before by the user. You can use this to apply patch operations if your mod is being loaded for the very first time by the user.

# Parameters
* `string modId`: The modId of the mod you want to check.
