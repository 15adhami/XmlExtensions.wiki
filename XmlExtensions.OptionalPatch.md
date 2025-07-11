```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId></modId>
    <key></key>
    <defaultValue></defaultValue>
    <keys>
        default = null
    </keys>
    <defaultValues>
        default = null
    </defaultValues>
    <logic>default = And</logic>
    <caseTrue>
        <!--Patch operations here-->
    </caseTrue>
    <caseFalse>
        <!--Patch operations here-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.OptionalPatch` is a patch operation that checks to see whether a boolean setting is true or false. It will create a new setting if a setting with `key` doesn't already exist.

# Parameters
* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `string key`: This is the key of the setting that will be checked.

* `bool defaultValue`: The default value of the mod setting. You MUST supply a value here, even if you already did in `XmlExtensions.CreateSettings` or `XmlExtensions.UseSetting`.

* `List<string> keys = null`: If provided, then all the given keys will be used. Cannot be used alongside of `<key>`.

* `List<bool> defaultValues = null`: The default values of the provided keys. You must apply values here, if `<keys>` is used. Cannot be used alongside `defaultValue`.

* `Logic logic = And`: What logic to use when using the keys given in `<keys>`. Can be `And` or `Or`. If `And`, then `caseTrue` will be applied only if all keys contain `true`, otherwise `caseFalse` is applied. If `Or`, then `caseTrue` is applied if at least one key provided is `true`, otherwise `caseFalse` is applied.

* `XmlContainer caseTrue = null`: The patches in this container will be run if the setting is true. Can be skipped if no patches are needed to be run.

* `XmlContainer caseFalse = null`: The patches in this container will be run if the setting is false. Can be skipped if no patches are needed to be run.

# Example
1. A basic toggleable patch:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>exampleMod</modId>
    <key>toggle</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="SomePatchOperation">
        </Operation>
    </caseTrue>
</Operation>
```

2. In this example, we will Log some text only if two specific keys are both `true`:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>your.modId</modId>
    <keys>
        <li>key1</li>
        <li>key2</li>
    </keys>
    <defaultValues>
        <li>true</li>
        <li>false</li>
    </defaultValues>
    <caseTrue>
        <!--Default logic is to apply And, so both must be true-->
        <Operation Class="XmlExtensions.Log">
            <text>both are true</text>
        </Operation>
    </caseTrue>
    <caseFalse>
        <Operation Class="XmlExtensions.Log">
            <text>At least one was false</text>
        </Operation>
    </caseFalse>
</Operation>
```
