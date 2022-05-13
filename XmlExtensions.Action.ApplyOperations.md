```xml
<Operation Class="XmlExtensions.Action.ApplyOperations">
    <apply>
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.Action.ApplyOperations` is an Action that allows you to apply normal patch operations. You may use this to apply patch operations mid-game, or after your settings menu is closed.

Note: The XML document that RimWorld uses to load Defs is only used during the initial loading sequence. Therefore you cannot run regular patch operations such as `PatchOperationReplace` mid-game. To edit Defs mid-game, either use DefDatabase operations or create a custom Action using C#.
 
# Parameters
* `XmlContainer apply`: The patches in this container will be applied.

# Example
In this example, we will print some text to the Log as soon as your menu is opened by the user. Add this to your SettingsMenuDef:
```xml
<preOpenActions>
    <li Class="XmlExtensions.Action.ApplyOperations">
        <apply>
            <Operation Class="XmlExtensions.Log">
                <text>Text here</text>
            </Operation>
        </apply>
    </li>
</preOpenActions>
```