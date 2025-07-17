```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName></patchName>
    <arguments>
        <li>arg1</li>
        <!-- As many arguments as there are parameters -->
    </arguments>
</Operation>
```
# Description
`XmlExtensions.ApplyPatch` is a patch operation that allows you to call any [PatchDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchDef), using the arguments listed.
 
# Parameters
* `string patchName`: The `Name` attribute of the PatchDef you want to call.

* `List<string> arguments`: The list of arguments for the parameters in the PatchDef. The sizes of both lists must match for it to work properly.

# Example
Read [Custom Patches Using PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Custom-Patches-Using-PatchDefs)

A mod that makes good use of `XmlExtensions.ApplyPatch` and PatchDefs, is "Mood Matters". In this mod, various stats are scaled to the mood of colonists (by default work speed is 90% at min mood and 110% at max mood, for example). There are also settings which allow the user to disable the effect for each stat, and to adjust the strength of the effect for each one.

The mod makes use of PatchDefs to make it very easy to extend and affect more stats. For example, in order to make global work speed scale off mood, all you need to do is add the following patch:
```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>MoodMatters_MoodPatch</patchName>
    <arguments>
	<li>workspeed</li>         <!-- Name of stat (no spaces) -->
	<li>Global work speed</li> <!-- Label for settings menu -->
	<li>WorkSpeedGlobal</li>   <!-- defname of the StatDef -->
	<li>90</li>                <!-- Default min modifier -->
	<li>110</li>               <!-- Default max modifier -->
    </arguments>
</Operation>
```
The above patch will even add new settings for that stat to the menu. Using PatchDefs reduced the line count of this mod from over 1000 to under 200. It will also be much easier to maintain in the future, as only one PatchDef needs to be edited. It is recommended you read [Creating A Full Mod: Mood Matters](https://github.com/15adhami/XmlExtensions/wiki/Creating-A-Full-Mod:-Mood-Matters).