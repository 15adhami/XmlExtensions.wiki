Normally, XML patching is stateless: each operation runs independently. But with a [SlateDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SlateDef), you can store temporary state across patch operations — like writing on a chalkboard while you work.

SlateDefs are particularly useful when you're building up dynamic structures across loops or conditionals, and need to track context between steps.

Tip: If you're using SlateDefs heavily, consider putting them in a separate XML file. See [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) for details.

## Basic Idea
Let’s say we want to generate a settings menu that lists the label of every `AbilityDef` — one per setting. Here's a simple version of that:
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
This works, but the list could get too long. You could instead place the labels side-by-side, alternating between the left and right columns. This is a situation where the patch needs to maintain memory to remember which column to place into next. So we will use a `SlateDef`. 

### Step 1: Placeholder Settings Menu
Create a placeholder `SplitColumn` element in your `SettingsMenuDef`:
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.SplitColumn">
            <tag>columns</tag> <!-- So we can easily find this later with xpath -->
            <leftCol/>
            <rightCol/>
        </li>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
### Step 2: Create a SlateDef

Next, we will create a SlateDef in our `/Defs` folder that will store which column we will add to next:
```xml
<XmlExtensions.SlateDef Name="exampleMod_Slate" Abstract="True">
    <column>left</column> <!-- Start with left column -->
</XmlExtensions.SlateDef>
```
### Step 3: Alternate Columns with Patch Logic

Use a `ForEach` to loop over the labels and track state using the `SlateDef`. On each step, we:

1. Read the current value of `column` from the `SlateDef`

2. Add the label to either `leftCol` or `rightCol`

3. Flip the `column` value in the `SlateDef`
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