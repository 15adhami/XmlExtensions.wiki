By creating a PatchDef, you are able to write custom PatchOperations. It is recommended that you read [Custom Patches Using PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Custom-Patches-Using-PatchDefs) first. Note that since SettingsMenuDefs are just like regular Defs, this means you can patch them using patch operations. So we will write a PatchDef which we will call that will patch the StatDef with the correct values, and then inject the settings for that StatDef to our menu.

We will begin by writing a PatchDef that will patch the StatDef. This is a copy of the our current patch:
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
So which values should become input parameters in our PatchDef? We need to abstract away any of the details specific to the MoveSpeed StatDef. So we will create input parameters for the text "movespeed" that appears within the names of all the keys; a parameter for the defName of the stat, since that is used in the xpaths; and what the default minimum and maximum values should be. So this is the PatchDef that we should add to the Defs folder:
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_PatchStat" Abstract="True">
    <parameters>
        <li>stat</li> <!--Name of stat (no spaces)-->
        <li>defName</li> <!--defName of stat-->
        <li>defaultMin</li> <!--Default min modifier-->
        <li>defaultMax</li> <!--Default max modifier-->
    </parameters>
    <apply>
        <Operation Class="XmlExtensions.OptionalPatch">
            <modId>steamname.moodmattersexample</modId>
            <key>{stat}toggle</key>
            <defaultValue>true</defaultValue>
            <caseTrue>
                <Operation Class="XmlExtensions.AggregateValues">
                    <valueOperations>
                        <!--Load the max mood modifier-->
                        <Operation Class="XmlExtensions.UseSetting">
                            <modId>steamname.moodmattersexample</modId>
                            <key>{stat}maxpercent</key>
                            <defaultValue>{defaultMax}</defaultValue>
                        </Operation>
                        <!--Load the min mood modifier-->
                        <Operation Class="XmlExtensions.UseSetting">
                            <modId>steamname.moodmattersexample</modId>
                            <key>{stat}minpercent</key>
                            <defaultValue>{defaultMin}</defaultValue>
                        </Operation>
                        <!--Convert max mood modifier to a multiplier-->
                        <Operation Class="XmlExtensions.CreateVariable">
                            <value>{{stat}maxpercent}</value>
                            <value2>100</value2>
                            <operation>/</operation>
                            <storeIn>{stat}max</storeIn>
                        </Operation>
                        <!--Convert min mood modifier to a multiplier-->
                        <Operation Class="XmlExtensions.CreateVariable">
                            <value>{{stat}minpercent}</value>
                            <value2>100</value2>
                            <operation>/</operation>
                            <storeIn>{stat}min</storeIn>
                        </Operation>
                    </valueOperations>
                    <apply>
                        <!--Some stats already have a <parts> node, so using SafeAdd instead-->
                        <Operation Class="XmlExtensions.PatchOperationSafeAdd">
                            <xpath>Defs/StatDef[defName="{defName}"]</xpath>
                            <safetyDepth>1</safetyDepth>
                            <value>
                                <parts>
                                    <li Class="StatPart_Mood">
                                        <factorFromMoodCurve>
                                            <points>
                                                <li>(0,{{stat}minmultiplier})</li>
                                                <li>(1,{{stat}maxmultiplier})</li>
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
Compare this PatchDef to the patch that we hard earlier. All we did was abstract the details specific to the MoveSpeed stat, and can now easily apply the patch to any StatDef. Also note that it is possible to use a variable inside the name of another variable (like in `{{stat}minpercent}`). Also because some StatDefs do not have a `<parts>` node already, we used [XmlExtensions.PatchOperationSafeAdd](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchOperationSafeAdd) instead.