With XML Extensions, it is possible to create "helper patches". These are equivalent to methods and functions from other programming languages. This is done by creating a [PatchDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchDef).

A PatchDef is a type of Def that allows you to write a custom patch operation using any number of parameters. You may then call it very quickly using [XmlExtensions.ApplyPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch). PatchDefs may call other PatchDefs, and even support recursion!

# Basic Use Case
Let's take a look at a basic use of a PatchDef to help you simplify your mod's patches. Assume you are trying to make a mod that rebalances certain psycasts using patches similar to these:
```xml
<!--Rebalancing Stun-->
<Operation Class="PatchOperationReplace">
    <xpath>Defs/AbilityDef[defName="Stun"]/statBases/Ability_EntropyGain</xpath>
    <value>
        <Ability_EntropyGain>16</Ability_EntropyGain>
    </value>
</Operation>
<Operation Class="PatchOperationReplace">
    <xpath>Defs/AbilityDef[defName="Stun"]/statBases/Ability_PsyfocusCost</xpath>
    <value>
        <Ability_PsyfocusCost>0.02</Ability_PsyfocusCost>
    </value>
</Operation>
<Operation Class="PatchOperationReplace">
    <xpath>Defs/AbilityDef[defName="Stun"]/statBases/Ability_Duration</xpath>
    <value>
        <Ability_Duration>4</Ability_Duration>
    </value>
</Operation>
```
Assume you have similar patches with different values for many other psycasts. It is tedious to copy/paste all these patches and just edit a few values everytime. In addition, if you need to change something about these patches, you need to edit the patches of every single psycast, meaning it is difficult to maintain as well. Instead, you can create a PatchDef that automates the patches for you. Add the following Def to your mod:
```xml
<!--Must be Abstract-->
<XmlExtensions.PatchDef Name="ExampleMod_Psycast_Patch" Abstract="True">
    <parameters>
        <li>def</li> <!--The defName of the psycast we want to edit-->
        <li>entropygain</li> <!--The new Ability_EntropyGain value-->
        <li>psyfocus</li> <!--The new Ability_PsyfocusCost value-->
        <li>duration</li> <!--The new Ability_Duration value-->
    </parameters>
    <apply>
        <Operation Class="XmlExtensions.PatchOperationAddOrReplace">
            <!--Substituting {def} into the xpath-->
            <xpath>Defs/AbilityDef[defName="{def}"]/statBases</xpath>
            <value>
                <!--Using the parameter's value-->
                <Ability_EntropyGain>{entropygain}</Ability_EntropyGain>
            </value>
        </Operation>
        <Operation Class="XmlExtensions.PatchOperationAddOrReplace">
            <xpath>Defs/AbilityDef[defName="{def}"]/statBases</xpath>
            <value>
                <Ability_PsyfocusCost>{psyfocus}</Ability_PsyfocusCost>
            </value>
        </Operation>
        <Operation Class="XmlExtensions.PatchOperationAddOrReplace">
            <xpath>Defs/AbilityDef[defName="{def}"]/statBases</xpath>
            <value>
                <Ability_Duration>{duration}</Ability_Duration>
            </value>
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
So now if we run the PatchDef, it will patch the psycast with the values we inputted. The reason we switched to using `XmlExtensions.PatchOperationAddOrReplace` is because we want our PatchDef to be versatile; we don't want to have to check if a particular psycast already has a node or not (it might inherit from a parent psycast).

Finally, we call the PatchDef like so:
```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>ExampleMod_Psycast_Patch</patchName>
    <arguments>
        <li>Stun</li>
        <li>16</li>
        <li>0.02</li>
        <li>4</li>
    </arguments>
</Operation>
```
That's all you need to do! Just copy/paste this `ApplyPatch` call as many times as you want for all the psycasts you want to rebalance. In the future if you ever want to change what this mod does, all you need to do is edit one PatchDef, and it will apply to all the psycasts. If you make effective use of PatchDefs, you can make your mod very easy to maintain and extend; it will also greatly cut down on your XML line count.

See [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch#example) for a mod that makes good use of PatchDefs.

If you want to call a PatchDef in-game, such as calling a DefDatabase operation, you may make your PatchDef non-Abstract and reference it via defName instead.

# Recursion Example
As stated earlier, recursion is supported. However, only void return types are supported. This means that you need to be creative in how you use the input parameters if you want to emulate return types. This is an example of printing the fibonacci sequence:
```xml
<XmlExtensions.PatchDef Name="FibPatch" Abstract="True">
    <parameters>
	<li>val1</li> <!--The "previous" number in the sequence-->
	<li>val2</li> <!--The "current" number in the sequence-->
	<li>num</li> <!--The number of values we need to compute-->
    </parameters>
    <apply>
	<Operation Class="XmlExtensions.Log">
	    <text>{val2}</text> <!--Print the "current" number-->
	</Operation>
        <!--If num >= 2, we need to call this PatchDef again-->
	<Operation Class="XmlExtensions.IfStatement">
	    <condition Class="XmlExtensions.Boolean.Comparision">
		<value1>{num}</value1>
		<value2>2</value2>
		<relation>geq</relation>
	    </condition>
	    <caseTrue>
                <!--Used to reduce nesting-->
		<Operation Class="XmlExtensions.AggregateValues">
		    <valueOperations>
			<Operation Class="XmlExtensions.CreateVariable">
			    <value>{val1}</value>
			    <value2>{val2}</value2>
			    <operation>+</operation>
			    <storeIn>sum</storeIn> <!--Compute the sum of the previous two numbers-->
			</Operation>
			<Operation Class="XmlExtensions.CreateVariable">
			    <value>{num}</value>
			    <value2>1</value2>
			    <operation>-</operation>
			    <storeIn>newNum</storeIn> <!--Decrement num-->
			</Operation>
		    </valueOperations>
		    <apply>
			<Operation Class="XmlExtensions.ApplyPatch">
			    <patchName>FibPatch</patchName>
			    <arguments>
				<li>{val2}</li> <!--The "current" number is now the "previous" one-->
				<li>{sum}</li> <!--The sum is now the "current" number-->
				<li>{newNum}</li> <!--We need to compute one fewer values-->
			    </arguments>
			</Operation>
		    </apply>
		</Operation>
	    </caseTrue>
	</Operation>
    </apply>
</XmlExtensions.PatchDef>
```

Calling the PatchDef with n=10:
```xml
<Operation Class="XmlExtensions.Log">
    <text>The first 10 fibonacci numbers:</text>
</Operation>
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>FibPatch</patchName>
    <arguments>
	<li>0</li> <!--The "previous" number is 0-->
	<li>1</li> <!--The "current" number is the first 1 in the fibonacci sequence-->
	<li>10</li> <!--Compute 10 values-->
    </arguments>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/132842911-49d7aa50-e56c-4d7e-9772-70d00c685a0a.png)