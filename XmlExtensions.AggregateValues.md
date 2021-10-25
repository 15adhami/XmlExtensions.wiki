```xml
<Operation Class="XmlExtensions.AggregateValues">
    <valueOperations>
        <Operation Class="XmlExtensions.SomeValueOperation">
        </Operation>
        <!--As many variables as you want-->
    </valueOperations>
    <apply> 
        <!--Patch operations here-->
    </apply>
</Operation>
```
# Description
`XmlExtensions.AggregateValues` is a patch operation that does not add any new functionality, but simply reduces the need for nesting in your code. You may place as many operations that create variables as you want in `<valueOperations>`, and all of those variables will be created and applied to the operations in `<apply>`.

This operation allows you to create as many variables as you want, while only creating one layer of nesting.

# Parameters
* `XmlContainer valueOperations`: A collection of operations that output values into variables. You do not need to supply `<apply>` nodes for the operations in here. The variables get created one at a time, meaning that if an operation depends on the value of an operation before it, it will work as intended (see Examples). List of supported operations given below.

* `XmlContainer apply`: All occurrences of the variables will be replaced by their values. Then every operation defined in this container is applied.

### Supported Operations
These are the operations that you may place into `<valueOperations>`:

* `XmlExtensions.CreateVariable`

* `XmlExtensions.CumulativeMath`

* `XmlExtensions.EvaluateBoolean`

* `XmlExtensions.FindNodeInherited`

* `XmlExtensions.GetAttribute`

* `XmlExtensions.GetName`

* `XmlExtensions.UseSetting`

* `XmlExtensions.UseSettings`

* `XmlExtensions.UseSettingExternal`

* `XmlExtensions.UseSettingsExternal`

* `XmlExtensions.DefDatabaseCreateVariable` (Only works when applied in-game)

* `XmlExtensions.ApplyAction` (Only if the action has an output)

# Example
1. Here is a simple example of aggregating two variables then printing them:
```xml
<Operation Class="XmlExtensions.AggregateValues">
    <valueOperations>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>1<value>
            <storeIn>var1</storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>2<value>
            <storeIn>var2</storeIn>
        </Operation>
    </valueOperations>
    <apply>
        <Operation Class="XmlExtensions.Log">
            <text>{var1}</text>
        </Operation>
        <Operation Class="XmlExtensions.Log">
            <text>{var2}</text>
        </Operation>
    </apply>
</Operation>
```

2. Because the variables are created sequentially, you may use this operation to more conveniently apply a complex mathematical operation. In this example, we will apply the function f(x)=(2x+1)^2 to the value stored in a setting:
```xml
<Operation Class="XmlExtensions.AggregateValues">
    <valueOperations>
        <Operation Class="XmlExtensions.UseSetting">
            <modId>exampleMod</modId>
            <key>someKey</key>
            <defaultValue>1</defaultValue>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{someKey}<value>
            <value2>2<value2>
            <operation>*</operation>
            <storeIn>temp<storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{temp}<value>
            <value2>1<value2>
            <operation>+</operation>
            <storeIn>temp2<storeIn>
        </Operation>
        <Operation Class="XmlExtensions.CreateVariable">
            <value>{temp2}<value>
            <value2>2<value2>
            <operation>^</operation>
            <storeIn>output<storeIn>
        </Operation>
    </valueOperations>
    <apply>
        <Operation Class="XmlExtensions.Log">
            <text>{output}</text>
        </Operation>
    </apply>
</Operation>
```