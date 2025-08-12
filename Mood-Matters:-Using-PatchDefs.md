By creating a PatchDef, you are able to write custom PatchOperations. It is recommended that you read the first half of [Custom Patches Using PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Custom-Patches-Using-PatchDefs) first. Another major benefit is that it is possible to define these custom patch operations in different XML files, making your file structure easier to manage.

Note that since SettingsMenuDefs are just like regular Defs, this means you can patch them using patch operations. So we will write a PatchDef which will patch the StatDef with the correct values, and then write another PatchDef that will inject the settings for that StatDef to our menu. (Or you may combine these into one single PatchDef)

We will begin by writing a PatchDef that will patch the StatDef. For reference, this is a copy of our current patch so far (from the previous tutorial section):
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
                            <xpath>Defs/StatDef[defName="{defName}"]</xpath>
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
Compare this PatchDef to the patch that we had earlier. All we did was abstract the details specific to the MoveSpeed stat, and can now easily apply the patch to any StatDef. Also note that it is possible to use a variable inside the name of another variable (like in `{{stat}minpercent}`). Also because some StatDefs do not have a `<parts>` node already, we used [XmlExtensions.PatchOperationSafeAdd](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchOperationSafeAdd) instead.

Next, we will write a PatchDef that injects the settings into our settings menu using patch operations. This means we won't have to manually copy/paste them in our menu. But first, we should prepare our SettingsMenuDef to be ready to have settings injected into it. This is totally optional, but it makes it easier to target your xpath. Replace the SettingsMenuDef with this new one:
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>steamname.moodmattersexample</modId>
    <label>Mood Matters Example</label>
    <settings>
        <li Class="XmlExtensions.Setting.Text">
            <text>Mood Matters Example</text>
            <anchor>Middle</anchor>
            <font>Medium</font>
        </li>
        <li Class="XmlExtensions.Setting.GapLine"/>
        <li Class="XmlExtensions.Setting.Group">
            <tag>injectHere</tag>
            <settings>
                <!-- Will inject settings here -->
            </settings>
        </li>
        <li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
We used a [Setting.Group](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Group) to contain our settings. This setting does not do anything, it just makes it easier to inject/move/delete groups of settings. In addition, every setting has another node named `<tag>` which does nothing, it just exists to help you target nodes via xpath; we reference this Setting.Group by its `<tag>` node. Note that the Reference does not list `<tag>` as a possible input parameter, since it would be too redundant to list it everytime. The same applies to the `<showDimensions>` node of every Setting.

Now we will write the PatchDef that will inject the settings. Add this PatchDef to your mod:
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
            <xpath>Defs/XmlExtensions.SettingsMenuDef[modId="steamname.moodmattersexample"]/settings/li[tag="injectHere"]/settings</xpath>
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
So we now have a PatchDef that will actually patch the stat, and another PatchDef that will inject settings. Let's make a third PatchDef that simply calls the other two PatchDefs, so we will only have to call one. (It may seem redundant to have so many PatchDefs, but we will keep adding-on to them). Add this PatchDef to your mod:
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_FullPatch" Abstract="True">
    <parameters>
        <li>stat</li>       <!-- Name of stat (no spaces) -->
        <li>label</li>      <!-- Label for settings menu -->
        <li>defName</li>    <!-- defname of the StatDef -->
        <li>defaultMin</li> <!-- Default min modifier -->
        <li>defaultMax</li> <!-- Default max modifier -->
    </parameters>
    <apply>
        <!-- Apply the patch -->
        <Operation Class="XmlExtensions.ApplyPatch">
            <patchName>MoodMattersExample_PatchStat</patchName>
            <arguments>
                <li>{stat}</li>
                <li>{defName}</li>
                <li>{defaultMin}</li>
                <li>{defaultMax}</li>
            </arguments>
        </Operation>
    
        <!-- Inject settings to the menu -->
        <Operation Class="XmlExtensions.ApplyPatch">
            <patchName>MoodMattersExample_InjectSettings</patchName>
            <arguments>
                <li>{stat}</li>
                <li>{label}</li>
                <li>{defaultMin}</li>
                <li>{defaultMax}</li>
            </arguments>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
Now we have a single PatchDef that will patch a given stat, and create settings in your menu. We can now finally call this PatchDef for the MoveSpeed and the rest of the StatDefs like so:
```xml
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
```
We can also use `PatchOperationFindMod` to easily conditionally patch stats, such as Meditation Rate. This is how our menu looks at this point:
![image](https://user-images.githubusercontent.com/35755361/141252775-b49ff6dd-9b87-4188-8eda-a362e4f21b8c.png)

If you compare this image to the one in [Mood Matter's workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=2581603685), you will notice that the one in the workshop has two columns of settings rather than just one. We will cover how to do this by using SlateDefs.


[Next: Optimizing The Patches](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Optimizing-The-Patches)<br>
[Previous: Adding Settings](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Adding-Settings)