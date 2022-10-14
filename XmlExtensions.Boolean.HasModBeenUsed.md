```xml
<Operation Class="XmlExtensions.Boolean.HasModBeenUsed">
    <modId></modId>
</Operation>
```
# Description
`XmlExtensions.Boolean.HasModBeenUsed` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement`, `XmlExtensions.EvaluateBoolean`, or other `XmlExtensions.Boolean` patch operations. It returns `true` if the mod with the given modId has been loaded before by the user, and `false` if this is the first time the mod is being run. The operation checks whether the user has any saved settings for the given mod, so if the user deletes all the keys for the mod, it will count as not having been installed before. 

You can use this to apply specific patch operations only if your mod is being loaded for the very first time by the user.

# Parameters
* `string modId`: The modId of the mod you want to check.
