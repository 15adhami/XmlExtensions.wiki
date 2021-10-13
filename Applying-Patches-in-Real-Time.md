Using DefDatabase operations, it is possible to apply patch operations whenever you want, not just when the game is booting. You may apply these patches when your settings menu is closed, so avoid having the user having to reboot their game, for example. Let's look at an example of simply printing some text to the log when your settings menu is closed.

# Settings Menu Patches
Every SettingsMenuDef has the nodes `<preOpenActions>`, `<postCloseActions>`, and `<onFrameActions>`. We will use the `<postCloseActions>` to print some text to the log. Add this to your SettingsMenuDef:
```xml
<postCloseActions>
    <li Class="XmlExtensions.Action.ApplyOperations">
        <apply>
            <Operation Class="XmlExtensions.Log">
                <text>Text here</text>
            </Operation>
        </apply>
    </li>
</postCloseActions>
```
At this point the XML docuement that RimWorld uses during game boot is no longer active, meaning that any operations that use the document (such as `PatchOperationAdd`) will fail. You must use DefDatabase operations if you want to make edits.