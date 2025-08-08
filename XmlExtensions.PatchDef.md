```xml
<XmlExtensions.PatchDef Name="MyPatch" Abstract="True">
    <parameters>
        <li>param1</li>
        <li>param2</li>
        <!-- As many parameters as you need -->
    </parameters>
    <brackets>default = {}</brackets>
    <apply>
        <Operation Class="PatchOperation*">
            <!-- You can use {param1}, {param2}, etc. here -->
        </Operation>
        <!-- As many operations as you want -->
    </apply>
</XmlExtensions.PatchDef>
```
# Description
`XmlExtensions.PatchDef` allows you define reusable patch templates in XML — similar to writing functions or methods in a programming language. You can specify parameters, use them as variables inside patch operations, and then invoke your `PatchDef` from anywhere using [XmlExtensions.ApplyPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch).

PatchDefs need to be marked as `Abstract` since they are not meant to be loaded as active game content.

Combine with `Safe` patch operations (`SafeAdd`, `AddOrReplace`, etc) to write generic patches that won't error if the target is missing.
 
# Parameters
* `List<string> parameters`: The list of parameters to use in the PatchDef.

* `string brackets = {}`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable. Primarily used when you want to use the value within the name of an XML node itself (example: <(yourKey)></(yourKey)>)

* `XmlContainer apply`: The operations to run after parameter substitution. Variables will be replaced with the arguments provided by the `ApplyPatch` operation.

# Example
Read [Custom Patches Using PatchDefs](https://github.com/15adhami/XmlExtensions/wiki/Custom-Patches-Using-PatchDefs)

You must call your PatchDef using the `XmlExtensions.ApplyPatch` operation. Here's an example:

```xml
<Operation Class="XmlExtensions.ApplyPatch">
    <defName>MyPatch</defName> <!-- Name of patch -->
    <arguments>
        <li>value1</li> <!-- Input for param1 -->
        <li>value2</li> <!-- Input for param2 -->
    </arguments>
</Operation>
```
