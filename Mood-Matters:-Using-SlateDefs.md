[SlateDefs](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SlateDef) are used to give your mod temporary "memory" to work with. In this example of trying to inject settings alternating between two different columns, the PatchDef needs to remember which column that it injected to previously. If it injected to the left column last time, it needs to inject to the right next time, etc.

In essence, a SlateDef is just an abstract Def where you can safely do any patches on. Add this Def to your mod:
```xml
<XmlExtensions.SlateDef Name="MoodMattersExample_Slate" Abstract="True">
    <column>left</column>
</XmlExtensions.SlateDef>
```
This SlateDef only stores information about which column should be injected to next. Basically, what we will be doing is that every time our PatchDef is called, it will first check this SlateDef to see which column it should inject to, and inject to that one. It will then change the value in the `<column>` node to the opposite value (from left to right, or from right to left). For now, we need to prepare our SettingsMenuDef, replace it with this new one:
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
        <li Class="XmlExtensions.Setting.SplitColumn">
            <tag>injectHere</tag>
            <leftCol>
                <!-- Will inject settings here -->
            </leftCol>
            <rightCol>
                <!-- Will inject settings here -->
            </rightCol>
        </li>
        <li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
You can see that all we did was replace the Setting.Group with a Setting.SplitColumn. Now we need to edit the inject settings PatchDef to inject to the correct column. We will use [XmlExtensions.CreateVariable](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.CreateVariable) to load the value of the `<column>` node from the SlateDef into a variable. We will then use [XmlExtensions.PatchByCase](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchByCase) to do a different patch depending on the value. Replace the PatchDef with this one (Custom XML Documents removed for simplicity):
```xml
<XmlExtensions.PatchDef Name="MoodMattersExample_InjectSettings" Abstract="True">
    <parameters>
        <li>stat</li>       <!-- Name of stat (no spaces) -->
        <li>label</li>      <!-- Label for settings menu -->
        <li>defaultMin</li> <!-- Default min modifier -->
        <li>defaultMax</li> <!-- Default max modifier -->
    </parameters>
    <apply>
        <!-- Load the <column> value from the SlateDef -->
        <Operation Class="XmlExtensions.CreateVariable">
            <value>Defs/XmlExtensions.SlateDef[@Name="MoodMattersExample_Slate"]/column</value>
            <fromXml>true</fromXml>
            <storeIn>column</storeIn>
            <apply>
                <Operation Class="XmlExtensions.PatchByCase">
                    <value>{column}</value>
                    <cases>
                        <li>
                            <!-- leftCol case -->
                            <value>left</value>
                            <apply>
                                <Operation Class="PatchOperationAdd">
                                    <xpath>Defs/XmlExtensions.SettingsMenuDef[defName="MoodMattersExampleMenu"]/settings/li[tag="injectHere"]/leftCol</xpath>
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
                                <!-- Inject into rightCol next time -->
                                <Operation Class="PatchOperationReplace">
                                    <xpath>Defs/XmlExtensions.SlateDef[@Name="MoodMattersExample_Slate"]/column</xpath>
                                    <value>
                                        <column>right</column>
                                    </value>
                                </Operation>
                            </apply>
                        </li>
                        <li>
                            <!-- RightCol case -->
                            <value>right</value>
                            <apply>
                                <Operation Class="PatchOperationAdd">
                                    <xpath>Defs/XmlExtensions.SettingsMenuDef[modId="steamname.moodmattersexample"]/settings/li[tag="injectHere"]/rightCol</xpath>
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
                                <!-- Insert into leftCol next time -->
                                <Operation Class="PatchOperationReplace">
                                    <xpath>Defs/XmlExtensions.SlateDef[@Name="MoodMattersExample_Slate"]/column</xpath>
                                    <value>
                                        <column>left</column>
                                    </value>
                                </Operation>
                            </apply>
                        </li>
                    </cases>
                </Operation>
            </apply>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
We now have a menu that looks like the one from the workshop (image is slightly outdated):
![image](https://user-images.githubusercontent.com/35755361/141257583-bcfcfe7c-4b4c-4a86-b74c-081282b74d20.png)

And this is the full mod Mood Matters! This tutorial covered many of the main features of XML Extensions, however there are still more that this mod doesn't use. For example, it is possible to write auto-patchers by using XmlExtensions.ForEach and other related operations. You should also put the SlateDef in its own XML Document. If you want to add settings to your menu that XML Extensions doesn't support natively, you may embed your own C# code and write custom Settings. Read through the reference to see everything that this framework offers.

[Previous: Optimizing the Patches](https://github.com/15adhami/XmlExtensions/wiki/Mood-Matters:-Optimizing-The-Patches)