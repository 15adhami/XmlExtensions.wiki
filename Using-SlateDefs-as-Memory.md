By creating a SlateDef, you can essentially have a "chalkboard" to work with in your patches. You may temporarily store and use data in here. These can be very powerful if used properly. See [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.WhileLoop#example) for a very basic but useless example.

(If your mod is using SlateDefs heavily, consider putting them into their own XML document to speedup lookups. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches).)

Let's look at an example to see why SlateDefs can be useful:

Assume we want to make a settings menu that lists out the label of every AbilityDef. We can do this by the following patch:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/AbilityDef/label</xpath>
    <prefixLength>3</prefixLength>
    <storeIn>labelPath</storeIn>
    <apply>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{labelPath}</value>
            <fromXml>true</fromXml>
            <storeIn>label</storeIn>
            <apply>
                <Operation Class="PatchOperationAdd">
                    <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings</xpath>
                    <value>
                        <li Class="XmlExtensions.Setting.Text">
                            <text>{label}</text>
                        </li>
                    </value>
                </Operation>
            </apply>
        </Operation>
    </apply>
</Operation>
```
However, let's say that this list is too long for our liking and now we want to place the labels split between two columns. So after adding a label to the left column, the next label will be placed in the right column, after that the left column again, etc. In order to simplify the patch, let's place a placeholder `Setting.SplitColumn` into our menu to begin with, so it is will be easy to add labels to each column:
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>exampleMod</modId>
    <defName>exampleMod</defName>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.SplitColumn">
            <tag>columns</tag> <!--Will make it easier to reference in our xpath later-->
            <leftCol/> <!--Just making an empty list-->
            <rightCol/>
        </li>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
Next, we will create a SlateDef in our `/Defs` folder that will store which column we will add to next:
```xml
<XmlExtensions.SlateDef Name="exampleMod_Slate" Abstract="True">
    <column>left</column> <!--By default, Add to leftCol first-->
</XmlExtensions.SlateDef>
```
Finally, we load this value from the SlateDef into a variable, check what column to Add to using `PatchByCase`, and Add to that column:
```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/AbilityDef/label</xpath>
    <prefixLength>3</prefixLength>
    <storeIn>labelPath</storeIn>
    <apply>
        <!--Could have used AggregateValues to reduce nesting as well-->
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{labelPath}</value>
            <fromXml>true</fromXml>
            <storeIn>label</storeIn>
            <apply>
                <!--Load the column from the SlateDef-->
                <Operation Class="XmlExtensions.CreateVariable">
                    <value>Defs/XmlExtensions.SlateDef[@Name="exampleMod_Slate"]/column</value>
                    <fromXml>true</fromXml>
                    <storeIn>column</storeIn>
                    <apply>
                        <Operation Class="XmlExtensions.PatchByCase">
                            <value>{column}</value>
                            <cases>
                                <li>
                                    <value>left</value>
                                    <apply>
                                        <Operation Class="PatchOperationAdd"> 
                                            <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings/li[tag="columns"]/leftCol</xpath>
                                            <value>
				                <li Class="XmlExtensions.Setting.Text">
				                    <text>{label}</text>
				                </li>
			                    </value>
                                        </Operation>

                                        <!--Add to rightCol next time-->
                                        <Operation Class="PatchOperationReplace">
                                            <xpath>/Defs/XmlExtensions.SlateDef[@Name="exampleMod_Slate"]/column</xpath>
                                            <value>
                                                <column>right</column>
                                            </value>
                                        </Operation>
                                    </apply>
                                </li>
                                <li>
                                    <value>right</value>
                                    <apply>
                                        <Operation Class="PatchOperationAdd"> 
                                            <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings/li[tag="columns"]/rightCol</xpath>
                                            <value>
				                <li Class="XmlExtensions.Setting.Text">
				                    <text>{label}</text>
				                </li>
			                    </value>
                                        </Operation>

                                        <!--Add to leftCol next time-->
                                        <Operation Class="PatchOperationReplace">
                                            <xpath>/Defs/XmlExtensions.SlateDef[@Name="exampleMod_Slate"]/column</xpath>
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
        </Operation>
    </apply>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/133440975-bb5dd631-a8c3-4922-b649-d8411d872c1a.png)