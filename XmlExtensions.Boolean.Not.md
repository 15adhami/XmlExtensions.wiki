```xml
<Operation Class="XmlExtensions.Boolean.Not">
    <condition Class="XmlExtensions.Boolean.Something"> 
        <!--XmlExtensions.Boolean.Something code here-->
    </condition>
</Operation>
```
# Description
`XmlExtensions.Boolean.Not` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if only if at least the conditions evaluates to `false`.

# Parameters
* `XmlExtensions.Boolean condition`: This is the boolean patch operation to be evaluated.

# Example
Here is a simple example of setting the value of gold to be equal to the mass of plasteel:
```xml
<Operation Class="XmlExtensions.CreateVariable">
    <storeIn>valPlasteel</storeIn>
    <value>Defs/ThingDef[defName="Plasteel"]/statBases/Mass</value>
    <fromXml>true</fromXml>
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="Gold"]/statBases/MarketValue</xpath>
            <value>
                <MarketValue>{valPlasteel}</MarketValue>
            </value>
        </Operation>
    </apply>
</Operation>
```

