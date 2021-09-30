```xml
<Operation Class="XmlExtensions.PatchByCase">
    <value></value>
    <cases>
        <li>
            <value></value>
            <apply>
                <Operation Class="SomePatchOperation">
                </Operation>
                <!--As many operations as you want-->
            </apply>
        </li>
        <!--As many cases as you want-->
    </cases>
</Operation>
```
# Description
`XmlExtensions.PatchByCase` is a patch operation that essentially behaves as a long if-else chain. The parameter `<value>` is compared to the value in every case in `<cases>`, if it finds it match, it runs the operations in `<apply>`. If it doesn't find any matches at all, it will run the first case by default.

You can dedicate the first case as a "default" case by setting its `<value>` parameter to something you know will never be matched. That way it will act as the "else" case to the if-else chain.

This operation is useful when used alongside `XmlExtensions.Setting.RadioButton`. You can use `XmlExtensions.UseSetting` along with this operation to apply different patches depending on which radio button is selected. 

# Parameters
* `value`: The value that you are testing.

* `List<Case> cases`: The list of cases. Each case contains a value that will be compared to, and an `<apply>` node that contains all the operations that will be run if matched.

# Example
Assume that the key `radioKey` is a key for a setting that is associated to a `Setting.RadioButtons`. The key can have the values `option1`, `option2`, `option3` in this example. If you want to apply different patches depending on what the user selected in the radio buttons, use this patch:
```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleMod</modId>
    <key>radioKey</key>
    <defaultValue>option1</defaultValue>
    <apply>
        <Operation Class="XmlExtensions.PatchByCase">
            <value>{radioKey}</value>
            <cases>
                <li>
                    <value>option1</value>
                    <apply>
                        <!--Operations here-->
                    </apply>
                </li>
                <li>
                    <value>option2</value>
                    <apply>
                        <!--Operations here-->
                    </apply>
                </li>
                <li>
                    <value>option3</value>
                    <apply>
                        <!--Operations here-->
                    </apply>
                </li>
            </cases>
        </Operation>
    </apply>   
</Operation>
```
Read [Using SlateDefs to Store Values](https://github.com/15adhami/XmlExtensions/wiki/Using-SlateDefs-to-Store-Values)
