With XML Extensions, you can create "helper patches" — reusable patch templates that act like functions or methods in a traditional programming language. These are defined using [XmlExtensions.PatchDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchDef), and invoked with [XmlExtensions.ApplyPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch).

PatchDefs can:

* Accept parameters (used as {param} placeholders)

* Call other PatchDefs

* Even use recursion (with some constraints)

# Basic Use Case
Imagine you are rebalancing several psycasts in your mod. Without PatchDefs, you'd write something like:
```xml
<!-- Rebalancing Stun -->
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
If you're doing this for multiple psycasts, it quickly becomes tedious and hard to maintain.

### Solution: Using a PatchDef
Instead, you can create a PatchDef that defines a reusable patch template once. Add the following Def to your mod:
```xml
<!-- Must be Abstract -->
<XmlExtensions.PatchDef Name="ExampleMod_Psycast_Patch" Abstract="True">
    <parameters>
        <li>def</li>         <!-- The defName of the psycast we want to edit -->
        <li>entropygain</li> <!-- The new Ability_EntropyGain value -->
        <li>psyfocus</li>    <!-- The new Ability_PsyfocusCost value -->
        <li>duration</li>    <!-- The new Ability_Duration value -->
    </parameters>
    <apply>
        <Operation Class="XmlExtensions.PatchOperationAddOrReplace">
            <!-- Substituting {def} into the xpath -->
            <xpath>Defs/AbilityDef[defName="{def}"]/statBases</xpath>
            <value>
                <!-- Using the parameter's value -->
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
So now if we run the `PatchDef`, it will patch the psycast with the values we inputted. The reason we switched to using `PatchOperationAddOrReplace` is because we want our PatchDef to be versatile; we don't want to have to check if a particular psycast already has a node or not (it might inherit from a parent psycast).

### Calling the PatchDef
Finally, we call the PatchDef like so:
```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>ExampleMod_Psycast_Patch</patchName>
    <arguments>
        <li>Stun</li> <!-- The defName -->
        <li>16</li>   <!-- Ability_EntropyGain value -->
        <li>0.02</li> <!-- Ability_PsyfocusCost value -->
        <li>4</li>    <!-- Ability_Duration value -->
    </arguments>
</Operation>
```
That's all you need to do! Just copy/paste this `ApplyPatch` call as many times as you want for all the psycasts you want to rebalance. In the future if you ever want to change what this mod does, all you need to do is edit one PatchDef, and it will apply to all the psycasts. If you make effective use of PatchDefs, you can make your mod very easy to maintain and extend; it will also greatly cut down on your XML line count.

See [ApplyPatch example](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch#example) for real-world usage.

# Recursion Example
As stated earlier, recursion is supported. While PatchDefs can’t return values (they’re _void-only_), you can emulate complex behavior using creative parameter passing.

Here’s an example that prints the Fibonacci sequence:
```xml
<XmlExtensions.PatchDef Name="FibPatch" Abstract="True">
    <parameters>
	<li>val1</li> <!-- Previous number -->
	<li>val2</li> <!-- Current number -->
	<li>num</li>  <!-- Remaining iterations -->
    </parameters>
    <apply>
        <!-- Print current number -->
	<Operation Class="XmlExtensions.Log">
	    <text>{val2}</text>
	</Operation>

        <!-- If num >= 2, recurse -->
	<Operation Class="XmlExtensions.IfStatement">
	    <condition Class="XmlExtensions.Boolean.Comparision">
		<value1>{num}</value1>
		<value2>2</value2>
		<relation>geq</relation>
	    </condition>
	    <caseTrue>
                <!-- Compute next values and call FibPatch again -->
		<Operation Class="XmlExtensions.AggregateValues">
		    <valueOperations>
			<Operation Class="XmlExtensions.CreateVariable">
			    <value>{val1}</value>
			    <value2>{val2}</value2>
			    <operation>+</operation>
			    <storeIn>sum</storeIn>    <!-- Compute the sum of the previous two numbers -->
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
				<li>{val2}</li>   <!-- The "current" number is now the "previous" one -->
				<li>{sum}</li>    <!-- The sum is now the "current" number -->
				<li>{newNum}</li> <!-- Input new remaining iteration count -->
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
	<li>0</li>  <!-- Initial val1 -->
	<li>1</li>  <!-- Initial val2 -->
	<li>10</li> <!-- Compute 10 numbers -->
    </arguments>
</Operation>
```
![image](https://user-images.githubusercontent.com/35755361/132842911-49d7aa50-e56c-4d7e-9772-70d00c685a0a.png)