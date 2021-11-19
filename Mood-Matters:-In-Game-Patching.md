The final feature we will add to our mod is directly patching the DefDatabase after the user closes your settings menu. Having some knowledge on basic OOP principles would help, but is not required. It would be useful to have a decompiler such as ILSpy, or any other of your choice. Please read [Using DefDatabase Operations](https://github.com/15adhami/XmlExtensions/wiki/Using-DefDatabase-Operations) first.

If you read the reference for [SettingsMenuDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef), you will notice that there is a node called `<postCloseActions>`. In here you may place `Actions`, which are basically pieces of C# code you can write. XML Extensions comes with one pre-made called [Action.ApplyOperations](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.ApplyOperations) which allows you to run regular patch operations. For now, create a placeholder `postCloseActions` in your SettingsMenuDef:
```xml
<!--DefDatabase operations will be injected here-->
<postCloseActions>
</postCloseActions>
```

Next, we will write a new PatchDef called "MoodMattersExample_InjectActions" which will inject the `Action.ApplyOperations` calls. In this PatchDef, we will use `PatchOperationAdd` to add a new `Action.ApplyOperations` to the already existing `postCloseActions` in our SettingsMenuDef. This `Action.ApplyOperations` will contain an `XmlExtensions.OptionalPatch` which will check the value of the toggle. If it is `false`, then we need to disable the StatPart. So we will use [XmlExtensions.DefDatabaseConditional](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.DefDatabaseConditional) to see if the StatPart exists, and if it does, remove it; if it does not exist, do nothing. On the other hand, if the toggle is `true`, then we need to use `XmlExtensions.DefDatabaseConditional` again to see if the StatPart exists; if it does not, we need to add it with the correct values; if it already exists, we need to replace it with a new one with updated values. This is the full PatchDef:
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_InjectActions" Abstract="True">
    <parameters>
        <li>stat</li> <!--Name of stat (no spaces)-->
        <li>defName</li> <!--defName for the stat-->
        <li>defaultMin</li> <!--Default min modifier-->
        <li>defaultMax</li> <!--Default max modifier-->
    </parameters>
    <apply>
        <Operation Class="PatchOperationAdd">
            <xpath>Defs/XmlExtensions.SettingsMenuDef[defName="MoodMattersExampleMenu"]/postCloseActions</xpath>
            <value>
                <li Class="XmlExtensions.Action.ApplyOperations">
                    <apply>
                        <Operation Class="XmlExtensions.OptionalPatch">
                            <modId>steamname.moodmattersexample</modId>
                            <key>{stat}toggle</key>
                            <defaultValue>true</defaultValue>
                            <caseTrue>
                                <!--The setting is set to true, so we need to add the StatPart with the new values-->
                                <Operation Class="XmlExtensions.AggregateValues">
                                    <valueOperations>
                                        <Operation Class="XmlExtensions.UseSetting">
                                            <modId>steamname.moodmattersexample</modId>
                                            <key>{stat}maxpercent</key>
                                            <defaultValue>{defaultMax}</defaultValue>
                                        </Operation>
                                        <Operation Class="XmlExtensions.UseSetting">
                                            <modId>steamname.moodmattersexample</modId>
                                            <key>{stat}minpercent</key>
                                            <defaultValue>{defaultMin}</defaultValue>
                                        </Operation>
                                        <Operation Class="XmlExtensions.CreateVariable">
                                            <storeIn>{stat}max</storeIn>
                                            <value>{{stat}maxpercent}</value>
                                            <value2>100</value2>
                                            <operation>/</operation>
                                        </Operation>
                                        <Operation Class="XmlExtensions.CreateVariable">
                                            <storeIn>{stat}min</storeIn>
                                            <value>{{stat}minpercent}</value>
                                            <value2>100</value2>
                                            <operation>/</operation>
                                        </Operation>
                                    </valueOperations>
                                    <apply>
                                        <!--Use DefDatabase operations instead-->
                                        <Operation Class="XmlExtensions.DefDatabaseConditional">
                                            <objPath>StatDef/[defName="{defName}"]/parts/[@Class="StatPart_Mood"]</objPath>
                                            <caseTrue>
                                                <!--If the StatPart exists already (if the user only changes the min/max values), then just update the numbers-->
                                                <Operation Class="XmlExtensions.DefDatabaseOperationReplace">
                                                    <objPath>StatDef/[defName="{defName}"]/parts/[@Class="StatPart_Mood"]/factorFromMoodCurve/points</objPath>
                                                    <value>
                                                        <points>
                                                            <li>(0,{{stat}min})</li>
                                                            <li>(1,{{stat}max})</li>
                                                        </points>
                                                    </value>
                                                </Operation>
                                            </caseTrue>
                                            <caseFalse>
                                                <!--If the StatPart does not exist (the user had previously disabled the setting), then add the StatPart-->
                                                <Operation Class="XmlExtensions.DefDatabaseOperationAdd">
                                                    <objPath>StatDef/[defName="{defName}"]/parts</objPath>
                                                    <value>
                                                        <li Class="StatPart_Mood">
                                                            <factorFromMoodCurve>
                                                                <points>
                                                                    <li>(0,{{stat}min})</li>
                                                                    <li>(1,{{stat}max})</li>
                                                                </points>
                                                            </factorFromMoodCurve>
                                                        </li>
                                                    </value>
                                                </Operation>
                                            </caseFalse>
                                        </Operation>
                                    </apply>
                                </Operation>
                            </caseTrue>
                            <caseFalse>
                                <!--The setting is set to false, so we need to remove the StatPart-->
                                <Operation Class="XmlExtensions.DefDatabaseConditional">
                                    <objPath>StatDef/[defName="{defName}"]/parts/[@Class="StatPart_Mood"]</objPath>
                                    <caseTrue>
                                        <!--If the StatPart exists, remove it-->
                                        <Operation Class="XmlExtensions.DefDatabaseOperationRemove">
                                            <objPath>StatDef/[defName="{defName}"]/parts/[@Class="StatPart_Mood"]</objPath>
                                        </Operation>
                                    </caseTrue>
                                </Operation>
                            </caseFalse>
                        </Operation>
                    </apply>
                </li>
            </value>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
Explanation of the objPath `StatDef/[defName="{defName}"]/parts/[@Class="StatPart_Mood"]`: The objPath starts with "StatDef", which will return a list of every StatDef. So we now need to filter from this list using brackets "[]"; we pick the StatDef that matches the given defName. Now that we have the StatDef, we select the object contained in the "parts" field. This object is a list of StatParts, so again we must filter using brackets "[]", this time we will pick the StatPart with the given class type.

Finally, edit the overall "MoodMattersExample_FullPatch" PatchDef to also call this new one:
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_FullPatch" Abstract="True">
    <parameters>
        <li>stat</li> <!--Name of stat (no spaces)-->
        <li>label</li> <!--Label for settings menu-->
        <li>defName</li> <!--defname of the StatDef-->
        <li>defaultMin</li> <!--Default min modifier-->
        <li>defaultMax</li> <!--Default max modifier-->
    </parameters>
    <apply>
    
        <!--Apply the initial patch-->
        <Operation Class="XmlExtensions.ApplyPatch">
            <patchName>MoodMattersExample_PatchStat</patchName>
            <arguments>
                <li>{stat}</li>
                <li>{defName}</li>
                <li>{defaultMin}</li>
                <li>{defaultMax}</li>
            </arguments>
        </Operation>
    
        <!--Add new settings to the menu-->
        <Operation Class="XmlExtensions.ApplyPatch">
            <patchName>MoodMattersExample_InjectSettings</patchName>
            <arguments>
                <li>{stat}</li>
                <li>{label}</li>
                <li>{defaultMin}</li>
                <li>{defaultMax}</li>
            </arguments>
        </Operation>

        <!--Add the Actions to the menu-->
        <Operation Class="XmlExtensions.ApplyPatch">
            <patchName>MoodMattersExample_InjectActions</patchName>
            <arguments>
                <li>{stat}</li>
                <li>{defName}</li>
                <li>{defaultMin}</li>
                <li>{defaultMax}</li>
            </arguments>
        </Operation>
        
    </apply>
</XmlExtensions.PatchDef>
```
And this is the full mod Mood Matters! This tutorial covered many of the main features of XML Extensions, however there are still more that this mod doesn't use. For example, it is possible to write auto-patchers by using `XmlExtensions.ForEach` and other related operations. You can also speedup patches by creating custom XML documents. If you want to add settings to your menu that XML Extensions doesn't support natively, you may embed your own C# code and write custom Settings. Read through the reference to see everything that this framework offers.

[Previous: Using SlateDefs](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Using-SlateDefs)
