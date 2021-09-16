With XML Extensions, it is possible to create "helper patches". These are equivalent to methods and functions from other programming languages. This is done by creating a [PatchDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchDef).

A PatchDef is a type of Def that allows you to write a custom patch operation using any number of parameters. You may then call it very quickly using [XmlExtensions.ApplyPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch). PatchDefs may call other PatchDefs, and even support recursion!

# Simple Example
Let's take a look at the most simple example: a PatchDef that prints the input. Place this Def anywhere in the Defs folder of your mod:
```xml
<!--Make it Abstract-->
<XmlExtensions.PatchDef Name="exampleMod_ExamplePatch" Abstract="True">
    <parameters>
        <li>param1</li> <!--We will print any text that is inputted here-->
    </parameters>
    <apply>
        <Operation Class="XmlExtensions.Log">
            <text>{param1}</text> <!--Substituting the parameter value-->
        </Operation>
    </apply>
</XmlExtensions.PatchDef>
```
You then call this patch like so:
```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <patchName>exampleMod_ExamplePatch</patchName>
    <arguments>
        <li>Print this text</li> <!--The argument for param1-->
    </arguments>
</Operation>
```
That's all you need to do! If you make effective use of PatchDefs, you can make your mod very easy to maintain and extend; it will also greatly cut down on your XML line count.

See [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch#example) for a mod that makes good use of PatchDefs.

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