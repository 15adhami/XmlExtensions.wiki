Note: This tutorial is under construction

In this tutorial, we will show how to create the mod [Mood Matters](https://steamcommunity.com/sharedfiles/filedetails/?id=2581603685). We will go step-by-step and slowly add features until we end up with the final mod.

This tutorial will use many features that XML Extensions offers, and is a good way to get acquainted with this framework.

The main topics that will be covered:
* Creating a SettingsMenuDef

* Using some of the new patch operations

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