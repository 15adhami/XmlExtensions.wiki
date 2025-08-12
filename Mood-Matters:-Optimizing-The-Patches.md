Although the mod is complete, we can optimize the patches to make them much faster. The slowest parts of XML patching in RimWorld are the XPath lookups. Because RimWorld throws all Defs into a single large XML document, everytime an XPath lookup is done, RimWorld searches _every single Def in the game_. This quickly scales in load time as more Defs and more patches are loaded in a modlist. 

XML Extensions includes tools to help you reduce the impact of your mod on load time. Using these tools, your mod can be made to run _very fast_, even if your patches are extremely complex. We will use some of these features in Mood Matters.

The idea is to notice that we are repeatedly patching the same SettingsMenuDef, and are only patching StatDefs. This means we can create a new XML Document  which only contains the SettingsMenuDef, and create a second document which contains all StatDefs. Then when we perform XPath lookups they will be very quick.

## Creating XML Documents
We will first optimize the SettingsMenuDef patching. Add these two patches to the top and bottom of the patch file: (If your patches are split across multiple files, you can create a new file called `AAA.xml` which guarantees the first patch will be run first, then another document called `ZZZ.xml` for the final patch)

```xml
<!-- Add this to the top of the file -->
<!-- Move the SettingsMenuDef to its own XML Doc for faster XPath lookups -->
<Operation Class="XmlExtensions.CreateDocument">
    <docName>SettingsMenuDoc</docName>
    <xpath>Defs/XmlExtensions.SettingsMenuDef[modId="steamname.moodmattersexample"]</xpath> <!-- Targeting the SettingsMenuDef for Mood Matters -->
</Operation>

<!-- Patches start here -->
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>MoodMattersExample_FullPatch</patchName>
    <arguments>
        <li>movespeed</li>  <!-- Name of stat (no spaces) -->
        <li>Move Speed</li> <!-- Label for settings menu -->
        <li>MoveSpeed</li>  <!-- defname of the StatDef -->
        <li>90</li>         <!-- Default min modifier -->
        <li>110</li>        <!-- Default max modifier -->
    </arguments>
</Operation>

<!-- All remaining patches here -->

<!-- Add this to the bottom of the file -->
<!-- Merge the updated SettingsMenuDef back to the main Defs document -->
<Operation Class="XmlExtensions.MergeDocument">
    <docName>SettingsMenuDoc</docName>
</Operation>
```

Now we need to edit our PatchDefs so that they use the new XML Document. To do this, we need to add the `<xmlDoc>` node to all patch operations that need it. Any patch operation from XML Extensions supports this input parameter. We also then need to update the XPath so that it uses the `SettingsMenuDef` document rather than the `Defs` document.

```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_InjectSettings" Abstract="True">
    <parameters>
        <li>stat</li>       <!-- Name of stat (no spaces) -->
        <li>label</li>      <!-- Label for Checkbox -->
        <li>defaultMin</li> <!-- Default min modifier -->
        <li>defaultMax</li> <!-- Default max modifier -->
    </parameters>
    <apply>
        <Operation Class="PatchOperationAdd">
            <xpath>SettingsMenuDoc/XmlExtensions.SettingsMenuDef[modId="steamname.moodmattersexample"]/settings/li[tag="injectHere"]/settings</xpath>
            <xmlDoc>SettingsMenuDoc</xmlDoc> <!-- Apply in the SettingsMenuDoc, and update XPath -->
            <value>
                <li Class="XmlExtensions.Setting.Section">
                    <settings>
                        <li Class="XmlExtensions.Setting.Checkbox">
                            <label>{label}</label>
                            <key>{stat}toggle</key>
                            <highlight>false</highlight>
                        </li>
                        <li Class="XmlExtensions.Setting.Range">
                            <key>{stat}minpercent</key>
                            <key2>{stat}maxpercent</key2>
                            <defaultValue>{defaultMin}~{defaultMax}</defaultValue>
                            <min>0</min>
                            <max>200</max>
                        </li>
                    </settings>
                </li>
                <li Class="XmlExtensions.Setting.Gap">
                    <spacing>6</spacing>
                </li>
            </value>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
Now patching our settings menu will have essentially 0 overhead, because it is the only Def contained in its own document and XPath lookups will be instant. Now we will optimize the StatDef patching in a similar way. Add these two patches to the top and bottom of the patch file: (or use the same `AAA.xml` and `ZZZ.xml` files you created earlier)

```xml
<!-- Add this to the top of the file -->
<!-- Move the StatDefs to their own XML Doc for faster XPath lookups -->
<Operation Class="XmlExtensions.CreateDocument">
    <docName>StatDefDoc</docName>
    <xpath>Defs/StatDefs</xpath> <!-- Targeting all StatDefs -->
</Operation>

<!-- All remaining patches here -->

<!-- Add this to the bottom of the file -->
<!-- Merge the updated StatDefs back to the main Defs document -->
<Operation Class="XmlExtensions.MergeDocument">
    <docName>StatDefDoc</docName>
</Operation>
```

Now we update the PatchDef to use this new XML Document. Note that when we apply the `<xmlDoc>` parameter to an operation, all nested operations will also be applied to that document automatically, and we only need to update the XPath.
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_PatchStat" Abstract="True">
    <parameters>
        <li>stat</li>       <!-- Name of stat (no spaces) -->
        <li>defName</li>    <!-- defName of stat -->
        <li>defaultMin</li> <!-- Default min modifier -->
        <li>defaultMax</li> <!-- Default max modifier -->
    </parameters>
    <apply>
        <Operation Class="XmlExtensions.OptionalPatch">
            <modId>steamname.moodmattersexample</modId>
            <key>{stat}toggle</key>
            <defaultValue>true</defaultValue>
            <xmlDoc>StatDefsDoc</xmlDoc> <!-- Will automatically apply to nested operations, including vanilla and modded ones  -->
            <caseTrue>
                <Operation Class="XmlExtensions.AggregateValues">
                    <valueOperations>
                        <!-- Load the max mood modifier -->
                        <Operation Class="XmlExtensions.UseSetting">
                            <modId>steamname.moodmattersexample</modId>
                            <key>{stat}maxpercent</key>
                            <defaultValue>{defaultMax}</defaultValue>
                        </Operation>
                        <!-- Load the min mood modifier -->
                        <Operation Class="XmlExtensions.UseSetting">
                            <modId>steamname.moodmattersexample</modId>
                            <key>{stat}minpercent</key>
                            <defaultValue>{defaultMin}</defaultValue>
                        </Operation>
                        <!-- Convert max mood modifier to a multiplier -->
                        <Operation Class="XmlExtensions.CreateVariable">
                            <value>{{stat}maxpercent}</value>
                            <value2>100</value2>
                            <operation>/</operation>
                            <storeIn>{stat}max</storeIn>
                        </Operation>
                        <!-- Convert min mood modifier to a multiplier -->
                        <Operation Class="XmlExtensions.CreateVariable">
                            <value>{{stat}minpercent}</value>
                            <value2>100</value2>
                            <operation>/</operation>
                            <storeIn>{stat}min</storeIn>
                        </Operation>
                    </valueOperations>
                    <apply>
                        <!-- Some stats already have a <parts> node, so using SafeAdd instead -->
                        <Operation Class="XmlExtensions.PatchOperationSafeAdd">
                            <xpath>StatDefsDoc/StatDef[defName="{defName}"]</xpath> <!-- Replace docName with StatDefsDoc -->
                            <safetyDepth>1</safetyDepth>
                            <value>
                                <parts>
                                    <li Class="StatPart_Mood">
                                        <factorFromMoodCurve>
                                            <points>
                                                <li>(0,{{stat}min})</li>
                                                <li>(1,{{stat}max})</li>
                                            </points>
                                        </factorFromMoodCurve>
                                    </li>
                                </parts>
                            </value>
                        </Operation>
                    </apply>
                </Operation>
            </caseTrue>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```

After this, patching StatDefs will be much faster, because we will only be searching StatDefs when doing an XPath lookup; when previously it would search every Def in the game. Additionally, using PatchDefs made it much easier to add this upgrade to our mod.

[Next: Using SlateDefs](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Using-SlateDefs)<br>
[Previous: Using PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Using-PatchDefs)