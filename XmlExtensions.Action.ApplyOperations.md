```xml
<Operation Class="XmlExtensions.Action.ApplyOperations">
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.Action.ApplyOperations` is an Action that allows you to apply normal patch operations. You may use this to apply patch operations mid-game, or after your settings menu is closed.
 
# Parameters
* `XmlContainer apply`: The patches in this container will be applied.

# Example
In this example, we will run patch operations as soon as your menu is opened by the user. Add this to your SettingsMenuDef:
```xml
<preOpenActions>
    <li Class="XmlExtensions.Action.ApplyOperations">
        <apply>
            <Operation Class="SomePatchOperation">
            </Operation>
            <!--Patch operations here-->
        </apply>
    </Operation>
</preOpenActions>
```