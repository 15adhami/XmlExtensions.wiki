```xml
<Operation Class="XmlExtensions.CumulativeMath">
    <xpath></xpath>
    <storeIn></storeIn>
    <brackets>default = {}</brackets>
    <operation>default = ""</operation>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.CumulativeMath` is a patch operation that allows you to apply mathematical operations to all nodes returned by a given xpath, and store the result into a variable which can be used in any patch operation in `apply`.

# Parameters
* `string xpath`: xpath of the set of nodes you want to compute on.

* `string storeIn`: This is name of the variable that the final result will be stored in.

* `string brackets = "{}"`: The first character of this string is used as the left bracket in the variable, and the second character of the string is used as the right bracket in the variable.

* `string operation = ""` The operation that you want to apply to the set of nodes in the xpath. List of operation detailed below.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied.

### Possible operations:
* `+`: computes the total sum of every value stored in all the nodes

* `-`: is the negative of `+`

* `*`: computes the total sum of every value stored in all the nodes

* `average`: computes average of all the values stored in all the nodes

* `count`: returns the number of nodes referenced by the xpath

* `max`: returns the maximum of all the values

* `min`: returns the minimum of all the values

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

