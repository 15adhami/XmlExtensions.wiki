Note: Avoid using `<success>Always</success>`, it will hide errors and if something breaks, you will never know. The new operations XML Extensions includes makes this tag redundant anyway.

There is a [standalone version](https://steamcommunity.com/sharedfiles/filedetails/?id=3515858072) of the stack trace feature.

You can use the mod [XmlDocument Viewer](https://steamcommunity.com/sharedfiles/filedetails/?id=3548013918) to view the results of XML patches in-game.

## General Info
While XML Extensions is loaded in your mod list, any patch operations that fail will now generate a stack trace, so you may pinpoint specifically which operation failed. If you are using patch operations from XML Extensions, then they will sometimes even tell you in detail which part of the operation failed. It is important to note that only patch operation failure errors will be detected and given a stack trace for. If the error is, for example, adding `<comps>` to a `ResearchProjectDef`, then XML Extensions can't detect those kinds of errors.

The patch operation [XmlExtensions.Log](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Log) exists so you may print to the log to help debug.

You may use [XmlExtensions.StopwatchStart](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.StopwatchStart) and [XmlExtensions.StopwatchStop](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.StopwatchStop) to time how long your patches take to run.

The black screen errors that commonly occur when XML isn't formatted correctly will boot to the main menu and throw an error instead, as long as XML Extensions is active. The error message will contain "FATAL ERROR" and a stack trace, but that trace is usually something you don't need to worry about. You must read all the other errors and warnings to find the start of the chain of errors that eventually leads to the fatal error.

![image](https://user-images.githubusercontent.com/35755361/133527135-7568edd4-d6a7-4c11-9c74-5c594e95c2a2.png)



<!---
## Issue with defaultValue
A common error that can happen when making mods with XML Extensions is getting spammed with red errors when you open your mod's setting menu, or maybe when you are using ToggleableSettings and you show settings that were hidden. The reason this happens is because the setting doesn't have a value that can be assigned to it. Let's take a look at an example that will always trigger this issue, even though the XML code looks fine:

```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>exampleMod</modId>
    <key>exampleKey</key>
    <defaultValue>false</defaultValue>
    <caseTrue>
        <Operation Class="XmlExtensions.UseSetting">
            <modId>exampleMod</modId>
            <key>errorKey</key>
            <defaultValue>someValue</defaultValue>
            <apply>
            </apply>
        </Operation>
    </caseTrue>
</Operation>

<Operation Class="XmlExtensions.CreateSettings">
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>exampleKey</key>
            <label>Label here</label>
        </li>
        <li Class="XmlExtensions.Setting.Textbox">
            <key>errorKey</key>
            <label>Another label here</label>
        </li>
    </settings>
</Operation>
```
According to the reference, this should work. We don't need to give a defaultValue tag to the keys in CreateSettings because we are already using them in UseSetting, and gave them default values over there.

However, let's assume that we are a user who just downloaded this mod, and is booting up the game with it for the first time. The first patch operation is run and a key is created whose name is exampleKey, and it is given the value false. Because this value is false, the patch operation in caseTrue does not run at all. So next, CreateSettings is run, and your mod settings window is defined. Now when you go in game and open your settings menu, the first setting that will be drawn is the checkbox. It will be drawn with no issues. The next setting is the textbox corresponding to errorKey. But because the UseSetting patch operation for errorKey was never run, this key does not have a defaultValue, so XML Extensions won't know what value to print in the textbox, and an error is thrown every frame it attempts to draw the textbox.

**The solution to this problem is simple: just give a defaultValue to the key within CreateSettings as well**. For simplicity, you can do this every time and you are guaranteed to never run into this issue, but you will have to do a bit of extra typing.

Normally you don't have to give a setting a defaultValue twice, but in this situation it is mandatory. After settings are saved for every key, this error will never happen because it will always have a value to assign. Therefore, before you publish your mod you should try booting up the game without your mod, and delete your mod's settings in XML Extension's settings menu first. Then you can include your mod back in the load order and make sure it works on it's first boot. 

This is how the corrected code should look like:
```xml
<li Class="XmlExtensions.Setting.Textbox">
    <key>errorKey</key>
    <label>Another label here</label>
    <defaultValue>someValue</defaultValue>
</li>
```-->