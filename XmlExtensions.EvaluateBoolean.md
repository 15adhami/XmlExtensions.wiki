```xml
<Operation Class="XmlExtensions.EvaluateBoolean">
    <condition Class="XmlExtensions.Boolean.*">
    </condition>
    <storeIn></storeIn>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.EvaluateBoolean` is a patch operation that evaluates a boolean formula, and stores the result into a variable defined by `storeIn`.

# Parameters
* `XmlExtensions.Boolean condition`: The boolean operation that will be evaluated.

* `string storeIn`: This is name of the variable that the evaluated boolean will be stored in.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

# Example
Here is an example of printing whether or not the RecurveBow research project has a baseCost of at least 300:
```xml
<Operation Class="XmlExtensions.EvaluateBoolean">
    <condition Class="XmlExtensions.Boolean.Comparison">
        <value1>/Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</value1>
        <fromXml1>true</fromXml1>
        <value2>300</value>
        <relation>geq</relation>
    </condition>
    <storeIn>eval</storeIn> <!--Will store "true" if baseCost of RecurveBow research is at least 300-->
    <apply>
        <Operation Class="XmlExtensions.Log">
            <text>{eval}</text> 
        </Operation>
    </apply>
</Operation>
```
