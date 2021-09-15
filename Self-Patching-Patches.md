Using PatchDefs, it is possible to write a custom patch operation that patches itself! The main application for this is to write patch operations that can hold an internal "state". These type of patches can have the property that where each time you call it, even with the exact same inputs, the result might be different. Let's look at an example to see why this can be useful:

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
Next, we can use a PatchDef that has an internal state which gets flipped between two values each time the patch is run. The simplest way of running different patches depending on the state is by using `XmlExtensions.PatchByCase`. Take a look at the following PatchDef:
```xml
<XmlExtensions.PatchDef Name="exampleMod_AddLabel" Abstract="True">
    <parameters>
	<li>label</li>
    </parameters>
    <apply>
	<Operation Class="XmlExtensions.PatchByCase">
	    <value>0</value> <!--This value will be changed every time the PatchDef is run-->
	    <cases>
		<li>
		    <value>0</value>
		    <apply>
                        <!--Adding to leftCol-->
			<Operation Class="PatchOperationAdd"> 
                            <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings/li[tag="columns"]/leftCol</xpath>
			    <value>
				<li Class="XmlExtensions.Setting.Text">
				    <text>{label}</text>
				</li>
			    </value>
			</Operation>
			<Operation Class="PatchOperationReplace"> 
                            <xpath>Defs/XmlExtensions.PatchDef[@Name="exampleMod_AddLabel"]/apply/Operation/value</xpath>
			    <value>
				<value>1</value> <!--Add to rightCol next time-->
			    </value>
			</Operation>
		    </apply>
		</li>
		<li>
		    <value>1</value>
		    <apply>
                        <!--Adding to rightCol-->
			<Operation Class="PatchOperationAdd"> 
                            <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings/li[tag="columns"]/rightCol</xpath>
			    <value>
				<li Class="XmlExtensions.Setting.Text">
				    <text>{label}</text>
				</li>
			    </value>
			</Operation>
			<Operation Class="PatchOperationReplace">
                            <xpath>Defs/XmlExtensions.PatchDef[@Name="exampleMod_AddLabel"]/apply/Operation/value</xpath>
			    <value>
				<value>0</value> <!--Add to leftCol next time-->
			    </value>
			</Operation>
		    </apply>
		</li>
	    </cases>
	</Operation>
    </apply>
</XmlExtensions.PatchDef>
```
Finally, all we do is call this PatchDef instead of `PatchOperationAdd`:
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
                <Operation Class="XmlExtensions.ApplyPatch">
                    <patchName>exampleMod_AddLabel</patchName>
                    <arguments>
                        <li>{label}</li>
                    </arguments>
                </Operation>
            </apply>
        </Operation>
    </apply>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/133440975-bb5dd631-a8c3-4922-b649-d8411d872c1a.png)