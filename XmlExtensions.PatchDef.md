```xml
<XmlExtensions.PatchDef Name="PatchName" Abstract="True">
    <parameters>
        <li>param1</li>
        <!--As many parameters as you want-->
    </parameters>
    <apply>
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </apply>
</XmlExtensions.PatchDef>
```
# Description
`XmlExtensions.PatchDef` is a type of Def that allows you to write your own custom "helper patches". These are equivalent to methods/functions from other programming languages. You may define a list of parameters that you may use within `<apply>` as variables. You may then call the PatchDef with any arguments you want using `XmlExtensions.ApplyPatch`.

PatchDefs need to be Abstract because there is no point in them existing in the DefDatabase after the game finishes applying patches.

Using all the new `Safe` and other operations from XML Extensions will allow you to easily generalize your PatchDefs.
 
# Parameters
* `List<string> parameters`: The list of parameters to use in the PatchDef.

* `XmlContainer apply`: All occurrences of the parameters will be replaced by the values given as arguments in `XmlExtensions.ApplyPatch`. Then every operation defined in this container is applied.

# Example
Read "Custom Patches Using PatchDefs"

See [here](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyPatch#example) for a mod that makes good use of PatchDefs.
