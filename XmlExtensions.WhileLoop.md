```xml
<Operation Class="XmlExtensions.WhileLoop">
    <condition Class="XmlExtensions.Boolean.Something">
        <!--XmlExtensions.Boolean here-->
    </condition>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
Warning: Depending on how this operation is used, it may have on impact on loading times

# Description
`XmlExtensions.WhileLoop` is a patch operation that is meant to imitate the while loop that is standard in most programming languages. It takes a `XmlExtensions.Boolean` as input, and as long as it evaluates true, it will keep applying the patches in `<apply>`.

This operation is mostly useful when applied along with a SlateDef. Make sure that some operation in `<apply>` is affecting some node that `<condition>` will check (see example). 

# Parameters
* `XmlExtensions.Boolean condition`: The condition for the while loop. Will only accept one of the patch operations listed under `XmlExtensions.Boolean`.

* `XmlContainer apply`: As long as `condition` evaluates `true`, all patch operations under this container will be applied.

# Example
Here is an example of printing the numbers between 0 and 10:

```xml
<XmlExtensions.SlateDef Name="ExampleSlate" Abstract="True">
    <val>0</val>
</XmlExtensions.SlateDef>

<Operation Class="XmlExtensions.WhileLoop">
    <!--Check that <val> is less than or equal to 10-->
    <condition Class="XmlExtensions.Boolean.Comparison">
	<value1>Defs/XmlExtensions.SlateDef[@Name="ExampleSlate"]/val</value1>
	<fromXml1>true</fromXml1>
	<value2>10</value2>
	<relation>leq</relation>
    </condition>
    <apply>
        <!--Log the current value-->
	<Operation Class="XmlExtensions.Log">
	    <xpath>Defs/XmlExtensions.SlateDef[@Name="ExampleSlate"]/val</xpath>
	</Operation>

        <!--Increment <val>-->
	<Operation Class="XmlExtensions.PatchOperationMath">
	    <xpath>Defs/XmlExtensions.SlateDef[@Name="ExampleSlate"]/val</xpath>
	    <value>1</value>
	    <operation>+</operation>
	</Operation>
    </apply>
</Operation>
```
