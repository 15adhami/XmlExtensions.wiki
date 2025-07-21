```xml
<Operation Class="XmlExtensions.ForEachLoop">
    <xpath></xpath>
    <values>
        default = null
    </values>
    <mode>default = XPath</mode>
    <storeIn>default = value</storeIn>
    <apply> 
        <!-- Patch operations executed once per item -->
    </apply>
</Operation>
```
Warning: Depending on how its used, this operation may have an impact on loading times. Use `mode=LocalPatch` wherever possible. Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) to minimize the impact if needed.

# Description
`XmlExtensions.ForEachLoop` is a patch operation that mimics a `foreach` loop from programming languages. It allows you to iterate over:

* Each node matched by an XPath query, or

* A list of string values.

For every iteration, it applies the contents of the `<apply>` block with the current value stored in a variable you can reference (`{value}` by default).

This operation is useful for writing auto-patchers or for reducing lines of redundant XML code.

# Parameters
* `string xpath`: The XPath expression to evaluate. Iterates over each node found. Cannot be used with `values`.

* `List<string> values = null` A fixed list of values to iterate over. Use either this or `xpath`.

* `Mode mode = XPath`: How the operation should operate. Can be one of the following:<br>
`XPath`: Stores the xpath of each node into the variable.<br>
`InnerText`: Stores the inner text of the node (useful for copy/pasting/logging).<br>
`Node`: Stores the entire node into the variable (useful for copy/pasting/logging).<br>
`LocalPatch`: Directly applies the `<apply>` block to each node. This is much faster and is recommended to be used wherever possible. (`<storeIn>` not used)

* `string storeIn = value`: Name of the variable that holds the current item in the loop.

* `XmlContainer apply`: Block of operations to apply per item.

# Example
Assume you are calling the same PatchDef many times, but with just using a different input each time. Instead of copy/pasting the same patch every time, we can use a loop:
```xml
<Operation Class="XmlExtensions.ForEachLoop">
    <values>
        <li>value1</li>
        <li>value2</li>
        <li>value3</li>
    </values>
    <storeIn>value</storeIn>
    <apply> 
	<Operation Class="XmlExtensions.ApplyPatch">
	    <patchName>ExampleMod_Patch</patchName>
            <arguments>
                <li>{value}</li> <!-- Substituted on each iteration -->
            </arguments>
	</Operation>
    </apply>
</Operation>
```

Here is an example of logging the defName of every AbilityDef (It is important to try to `<mode>LocalPatch</mode>` wherever possible:
```xml
<Operation Class="XmlExtensions.ForEachLoop">
    <xpath>Defs/AbilityDef/defName</xpath> <!-- Iterate over the defName of every AbilityDef -->
    <mode>LocalPatch</mode>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>defName</xpath> <!-- The xpath is now relative to the defName node itself -->
	</Operation>
    </apply>
</Operation>
```