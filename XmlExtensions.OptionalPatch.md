```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId></modId>
    <key></key>
    <defaultValue></defaultValue>
    <caseTrue>
        <Operation Class="SomePatchOperation">
        </Operation>
    </caseTrue>
    <caseFalse>
        <Operation Class="SomePatchOperation">
        </Operation>
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.OptionalPatch` is a patch operation that checks to see whether a boolean setting is true or false. It will create a new setting if a setting with `key` doesn't already exist.

# Parameters
* `string modId`: A string which uniquely identifies your mod. Usually your mod name with no spaces is sufficient, it just needs to be unique enough where no one else will use the same ID for their mod.

* `string key`: This is the key of the setting that will be checked.

* `bool defaultValue`: The default value of the mod setting. You MUST supply a value here, even if you already did in `XmlExtensions.CreateSettings` or `XmlExtensions.UseSetting`.

* `XmlContainer caseTrue`: The patches in this container will be run if the setting is true. Can be skipped if no patches are needed to be run.

* `XmlContainer caseFalse`: The patches in this container will be run if the setting is false. Can be skipped if no patches are needed to be run.

# Example

See [here](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#toggleable-patch).
