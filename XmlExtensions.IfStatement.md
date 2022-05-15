```xml
<Operation Class="XmlExtensions.IfStatement">
    <condition Class="XmlExtensions.Boolean.Something">
        <!--XmlExtensions.Boolean patch here-->
    </condition>
    <caseTrue> 
        <!--Patch operations here-->
    </caseTrue>
    <caseFalse> 
        <!--Patch operations here-->
    </caseFalse>
</Operation>
```
# Description
`XmlExtensions.IfStatement` is a patch operation that is meant to imitate the if statement that is standard in most programming languages. It takes a `XmlExtensions.Boolean` as input, and depending what it evaluates to, runs the patches in `caseTrue` or `caseFalse`.

If you want to perform different patch operations based on the value of a variable/setting/xml node, then [XmlExtensions.PatchByCase](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchByCase) might be more useful.

# Parameters
* `XmlExtensions.Boolean condition`: The condition for the if statement. Will only accept one of the patch operations listed under `XmlExtensions.Boolean`. If the condition evaluates `true`, apply the patch operations under `caseTrue`, otherwise apply the operations under `caseFalse`.

* `XmlContainer caseTrue = null`: If `condition` evaluates `true`, all patch operations under this container will be applied.

* `XmlContainer caseFalse = null`: If `condition` evaluates `false`, all patch operations under this container will be applied.

# Example
Here is a (kind of pointless) example of using this operation to set the value of gold to 20 if the baseCose of the recurve bow research is equal to 400:

```xml
<Operation Class="XmlExtensions.IfStatement">
    <condition Class="XmlExtensions.Boolean.Comparison">
        <value1>Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</value1>
        <fromXml1>true</fromXml1>
        <value2>400</value2>
        <relation>eq</relation>
    </condition>
    <caseTrue> 
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="Gold"]/MarketValue</xpath>
            <value>
                <MarketValue>20</MarketValue>
            </value>
        </Operation>
    </caseTrue>
</Operation>
```
