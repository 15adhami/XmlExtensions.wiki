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
We can now simply go through every StatDef in the game, pick the ones that we want to scale based on mood, and add this StatPart to it, with any values we desire. You will notice that some StatDefs, such as GlobalLearningFactor, do not already have a `<parts>` node; and so you must add that along with the StatPart itself. (Do not actually make the patches for all the StatDefs yet)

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

We will now make the multiplier values customizable as well. We will use a [Setting.Range](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Range). If you read the reference for this setting, you will notice that it can accept two keys instead of just one. If two are provided, then the maximum and minimum values will be stored separately, which is what we need. So we can add the following setting underneath the checkbox:

```xml
<li Class="XmlExtensions.Setting.Range">
    <key>movespeedmin</key>
    <key2>movespeedmax</key2>
    <defaultValue>0.9~1.1</defaultValue>
    <min>0</min>
    <max>2</max>
    <decimals>2</decimals>
</li>
```
So the multipliers are being stored in their own keys. We can now use [XmlExtensions.UseSetting](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSetting) to use these values within a patch. Modify our earlier patch operation to this:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>steamname.moodmattersexample</modId>
    <key>movespeedtoggle</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="XmlExtensions.UseSetting">
            <modId>steamname.moodmattersexample</modId>
            <key>movespeedmin</key>
            <defaultValue>0.9</defaultValue>
            <apply>
                <Operation Class="XmlExtensions.UseSetting">
                    <modId>steamname.moodmattersexample</modId>
                    <key>movespeedmax</key>
                    <defaultValue>1.1</defaultValue>
                    <apply>
                        <Operation Class="PatchOperationAdd">
                            <xpath>Defs/StatDef[defName="MoveSpeed"]/parts</xpath>
                            <value>
                                <li Class="StatPart_Mood">
                                    <factorFromMoodCurve>
                                        <points>
                                            <li>(0,{movespeedmin})</li>
                                            <li>(1,{movespeedmax})</li>
                                        </points>
                                    </factorFromMoodCurve>
                                </li>
                            </value>
                        </Operation>
                    </apply>
                </Operation>
            </apply>
        </Operation>
    </caseTrue>
</Operation>
```

You can see that we called XmlExtensions.UseSetting two times, once for each setting. Then anywhere we want to use the values of those settings, we replaced that value with the name of the key, surrounded by brackets `{}`. If we want to use more settings, then we need to call XmlExtensions.UseSetting again, and add another layer of nesting to our code, which can be annoying. We can circumvent this by either using [XmlExtensions.UseSettings](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSettings), or by using [XmlExtensions.AggregateValues](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.AggregateValues). We will use AggregateValues in this case. AggregateValues essentially allows you to list out operations rather than requiring you to nest them. Replace the patch with this:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>steamname.moodmattersexample</modId>
    <key>movespeedtoggle</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="XmlExtensions.AggregateValues">
            <valueOperations>
                <Operation Class="XmlExtensions.UseSetting">
                    <modId>steamname.moodmattersexample</modId>
                    <key>movespeedmin</key>
                    <defaultValue>0.9</defaultValue>
                </Operation>
                <Operation Class="XmlExtensions.UseSetting">
                    <modId>steamname.moodmattersexample</modId>
                    <key>movespeedmax</key>
                    <defaultValue>1.1</defaultValue>
                </Operation>
            </valueOperations>
            <apply>
                <Operation Class="PatchOperationAdd">
                    <xpath>Defs/StatDef[defName="MoveSpeed"]/parts</xpath>
                    <value>
                        <li Class="StatPart_Mood">
                            <factorFromMoodCurve>
                                <points>
                                    <li>(0,{movespeedmin})</li>
                                    <li>(1,{movespeedmax})</li>
                                </points>
                            </factorFromMoodCurve>
                        </li>
                    </value>
                </Operation>
            </apply>
        </Operation>
    </caseTrue>
</Operation>
```

We are almost done with creating settings. There is one more minor detail which is optional to fix. If you boot into your menu, you will see that the Range setting allows you to pick a decimal value between 0 and 2. It is slightly more user-friendly to tell the user to pick a percentage from 0% to 200%, and then do the conversion yourself rather than making the user do it. One more thing we can do is surround the checkbox and the range setting with a [Setting.Section](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Section) to make it look nicer. This is how the final SettingsMenuDef should look like:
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
        <li Class="XmlExtensions.Setting.Section">
            <settings>
                <li Class="XmlExtensions.Setting.Checkbox">
                    <label>Move Speed</label>
                    <key>movespeedtoggle</key>
                    <defaultValue>true</defaultValue>
                </li>
                <li Class="XmlExtensions.Setting.Range">
                    <key>movespeedminpercent</key>
                    <key2>movespeedmaxpercent</key2>
                    <defaultValue>90~110</defaultValue>
                    <min>0</min>
                    <max>200</max>
                    <decimals>0</decimals>
                </li>
            </settings>
        </li>
        <!-- Add a small gap -->
        <li Class="XmlExtensions.Setting.Gap">
            <spacing>6</spacing>
        </li>
        <li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
We now have to convert these percentages to the actual multipliers by dividing by 100. [XmlExtensions.CreateVariable](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.CreateVariable) allows us to do mathematical operations. This operation is a very important operation that has many uses, so you might want to read through the entire reference page about it. Replace our earlier patch with this new one:
```xml
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>steamname.moodmattersexample</modId>
    <key>movespeedtoggle</key>
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="XmlExtensions.AggregateValues">
            <valueOperations>
                <Operation Class="XmlExtensions.UseSetting">
                    <modId>steamname.moodmattersexample</modId>
                    <key>movespeedminpercent</key>
                    <defaultValue>90</defaultValue>
                </Operation>
                <Operation Class="XmlExtensions.UseSetting">
                    <modId>steamname.moodmattersexample</modId>
                    <key>movespeedmaxpercent</key>
                    <defaultValue>110</defaultValue>
                </Operation>
                <Operation Class="XmlExtensions.CreateVariable">
                    <value>{movespeedminpercent}</value>
                    <value2>100</value2>
                    <operation>/</operation>
                    <storeIn>movespeedmin</storeIn>
                </Operation>
                <Operation Class="XmlExtensions.CreateVariable">
                    <value>{movespeedmaxpercent}</value>
                    <value2>100</value2>
                    <operation>/</operation>
                    <storeIn>movespeedmax</storeIn>
                </Operation>
            </valueOperations>
            <apply>
                <Operation Class="PatchOperationAdd">
                    <xpath>Defs/StatDef[defName="MoveSpeed"]/parts</xpath>
                    <value>
                        <li Class="StatPart_Mood">
                            <factorFromMoodCurve>
                                <points>
                                    <li>(0,{movespeedmin})</li>
                                    <li>(1,{movespeedmax})</li>
                                </points>
                            </factorFromMoodCurve>
                        </li>
                    </value>
                </Operation>
            </apply>
        </Operation>
    </caseTrue>
</Operation>
```
You can see, all we did was input {movespeedminpercent} immediately into a CreateVariable, and divided the value by 100. We then use this new value in our patch instead of the percentage value. We do the same thing for the maximum value as well.

This is how our settings menu looks like at this stage:
![image](https://user-images.githubusercontent.com/35755361/141226404-113fd103-081f-4327-9419-10cc663736ea.png)

It is possible to go through and copy/paste the Setting.Section and the patch operation, and edit the values and defNames, etc for the other Stats. However, you will notice that this is very tedious and that if you need to change how anything behaves in the future, it will be a passive pain to go through your entire mod and edit everything. Instead, you can write a custom patch operation by making a PatchDef. A PatchDef is essentially identical to a method from other programming languages, it allows to input any arguments you want, then it will run a series of patches you defined earlier.