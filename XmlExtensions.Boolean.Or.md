```xml
<Operation Class="XmlExtensions.Boolean.Or">
    <condition1 Class=XmlExtensions.Boolean.Something> 
        <!--XmlExtensions.Boolean code here-->
    </condition1>
    <condition2 Class=XmlExtensions.Boolean.Something> 
        <!--XmlExtensions.Boolean code here-->
    </condition2>
</Operation>
```
# Description
`XmlExtensions.Boolean.Or` is a patch operation that is meant to only be used in `XmlExtensions.IfStatement` or other `XmlExtensions.Boolean` patch operations. It evaluates `true` if only if at least one of the conditions evaluates to `true`.

# Parameters
* `XmlExtensions.Boolean condition1`: This is the first boolean patch operation to be evaluated.

* `XmlExtensions.Boolean condition2`: This is the second boolean patch operation to be evaluated. If at least one condition returned `true`, then this operation will also return `true`; otherwise it will return `false`.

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

