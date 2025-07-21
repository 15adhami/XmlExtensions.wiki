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
Warning: Depending on how its used, this operation may have an impact on loading times. Read [Optimizing Your Patches](https://github.com/15adhami/XmlExtensions/wiki/Optimizing-Your-Patches) to minimize the impact if needed.

# Description
`XmlExtensions.ForEachLoop` is a patch operation that is meant to imitate the foreach loop that is standard in most programming languages. It takes an xpath as input, and for each of the nodes returned by that xpath, it executes an operation while storing the xpath of the node into a variable for use in other patch operations.

It may also instead be given a list of values, which it will iterate over instead of the nodes in the xpath. In this case, it will simply iterate over the given list, and store each value into a variable.

This operation is useful for writing auto-patchers or for reducing lines of redundant XML code.

# Parameters
* `string xpath`: The XPath expression to evaluate. Iterates over each node found. Cannot be used with `values`.

* `List<string> values = null` A fixed list of values to iterate over. Use either this or `xpath`.

* `Mode mode = XPath`: How the operation should operate. Can be one of the following:<br>
`XPath`: Stores the xpath of each node into the variable.<br>
`InnerText`: Stores the inner text of the node (useful for copy/pasting/logging).<br>
`Node`: Stores the entire node into the variable (useful for copy/pasting/logging).<br>
`LocalPatch`: Performs patch operations to each node. This is much faster and is recommended to be used wherever possible.

* `string storeIn = value`: Name of the variable to store the current item. If using `xpath`, it stores the XPath to the current node. If using `values`, it stores the current value.

* `XmlContainer apply`: The patch operations in this container will be run at every iteration of the loop. The variable is substituted with the corresponding value.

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
    <xpath>Defs/AbilityDef[defName]</xpath> <!-- Iterate over every AbilityDef with a defName -->
    <mode>LocalPatch</mode>
    <apply> 
	<Operation Class="XmlExtensions.Log">
	    <xpath>AbilityDef/defName</xpath>
	</Operation>
    </apply>
</Operation>
```