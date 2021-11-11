Note: This tutorial is under construction

In this tutorial, we will show how to create the mod [Mood Matters](https://steamcommunity.com/sharedfiles/filedetails/?id=2581603685). We will go step-by-step and slowly add features until we end up with the final mod.

This tutorial will use many features that XML Extensions offers, and is a good way to get acquainted with this framework.

The main topics that will be covered:
* Creating a SettingsMenuDef

* Using a few of the new patch operations

* Creating PatchDefs

* Using SlateDefs

* Using DefDatabase operations

* Applying patches in-game

The only prerequisites to this tutorial are already knowing how to make an XML-based mod, and understanding basic xpath. Optionally, it would be useful to have an basic understanding of simple Object-Oriented-Programming (OOP) concepts, to make it easier to understand how to use the DefDatabase operations.

## Mood Matters
[Mood Matters](https://steamcommunity.com/sharedfiles/filedetails/?id=2581603685) ([Steam link](https://steamcommunity.com/sharedfiles/filedetails/?id=2581603685), [GitHub link](https://github.com/15adhami/MoodMatters)) is a mod that makes certain stats scale based on the colonist's mood. For example, if a pawn has low mood, it will make that pawn walk, work, sleep, eat, etc, slightly slower. But if the pawn has high mood, then they will do everything slightly faster. For example, colonists will walk 10% slower at minimum mood, and walk 10% faster at maximum mood. The way to implement this is by adding a new StatPart to the StatDef we want to modify.

## The Basic Patch
We will first create the fundamental patch operations that our mod will be based on. This does not require anything from XML Extensions.

First, let's make it so that colonists will walk 10% slower at minimum mood, and walk 10% faster at maximum mood. We can do this by adding the following patch operation to our mod:

```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/StatDef[defName="MoveSpeed"]/parts</xpath>
    <value>
	<li Class="StatPart_Mood">
	    <factorFromMoodCurve>
		<points>
		    <li>(0,0.9)</li> <!--at 0% mood, 90% factor-->
		    <li>(1,1.1)</li> <!--at 100% mood, 110% factor-->
		</points>
	    </factorFromMoodCurve>
	</li>
    </value>
</Operation>
```
We can now simply go through every StatDef in the game, pick the ones that we want to scale based on mood, and add this StatPart to it, with any values we desire. You will notice, however, that some StatDefs, such as GlobalLearningFactor, do not already have a `<parts>` node, and so you must add that along with the StatPart itself. (Do not actually make the patches for all the StatDefs yet)

Nonetheless, at this point we have a basic mod that we can already release after making a thumbnail and finalizing it. However, with the use of XML Extensions, we can do much more. We will continue by adding a settings menu to make the values customizable.

## Adding Settings
We will now add settings to the mod. For now, we will only be doing this for MoveSpeed. First we will add a checkbox to toggle the above patch. We use the [XmlExtensions.OptionalPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.OptionalPatch) patch operation to do this. Change the patch to this:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>steamname.moodmattersexample</modId>
    <key>movespeedtoggle</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
	<Operation Class="PatchOperationAdd">
	    <xpath>Defs/StatDef[defName="MoveSpeed"]/parts</xpath>
	    <value>
		<li Class="StatPart_Mood">
		    <factorFromMoodCurve>
			<points>
			    <li>(0,0.9)</li>
			    <li>(1,1.1)</li>
			</points>
		    </factorFromMoodCurve>
		</li>
	    </value>
	</Operation>
    </caseTrue>
</Operation>
```
In this patch operation, `<modId>` is used so XML Extensions can identify which mod is applying the patch. This should be unique from every other mod, usually you can set it to your packageId. The tag `<key>` is used to identify the specific setting that will be checked. If this setting is true, then it will apply every patch operation within `<caseTrue>`, otherwise it will apply every operation in `<caseFalse>`. The tag `<defaultValue>` is used to specify what value should the setting be when the mod is first installed on a user's computer. In this case, it will true, so we will automatically apply the patches unless the user decides to disable it.

However, we need to give the user a way to actually edit the setting. We will now create a [SettingsMenuDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef), which will create a settings menu for us. For now, this menu only contain the title of the mod, and a checkbox to set the above key to true/false. Add this Def to the Defs folder of your mod:
```xml
<XmlExtensions.SettingsMenuDef>
    <defName>MoodMattersExampleMenu</defName>
    <modId>steamname.moodmattersexample</modId>
    <label>Mood Matters Example</label>
    <settings>
        <li Class="XmlExtensions.Setting.Text">
            <text>Mood Matters Example</text>
            <anchor>Middle</anchor>
            <font>Medium</font>
        </li>
        <li Class="XmlExtensions.Setting.GapLine"/>
        <li Class="XmlExtensions.Setting.Checkbox">
            <label>Move Speed</label>
            <key>movespeedtoggle</key>
            <defaultValue>true</defaultValue>
        </li>
        <li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
Within this SettingsMenuDef, we gave it a defName, which can be basically anything you want, as long as no other mod will use the same name. We also defined the `<modId>` tag again, which should be set the same value as before. The `<label>` tag is what displays as your mod's name in your menu. And the `<settings>` node defines what settings are contained in your menu, you may place anything within the "Setting" section of the Reference in here.

In this case, we gave it a [Setting.Text](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Text) to display the name of our mod, we then placed a [Setting.GapLine](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.GapLine) to separate the title of the mod from the rest of the settings, placed a [Setting.Checkbox](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Checkbox) to allow the user to toggle the patch, and finally placed a [Setting.ResetSettings](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.ResetSettings) to allow the user to easily reset all the settings.

At this point, it is possible to boot the game and you can enable/disable the patch with the menu. Rebooting the game is required to apply the changes of course, since XML patching only occurs during boot. (We will make it so restarting is not required at the end of this tutorial)