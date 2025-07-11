```xml
<Operation Class="XmlExtensions.PatchByCase">
    <value></value>
    <defaultCase>default = null</defaultCase>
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
`XmlExtensions.PatchByCase` is a patch operation that essentially behaves as a switch-case block. The parameter `<value>` is compared to the value in every case in `<cases>`, if it finds a match, it runs the operations in `<apply>`. If it doesn't find any matches at all, it will run the case whose `<value>` is the same as `<defaultCase>`.

This operation is useful when used alongside [Setting.RadioButtons](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.RadioButtons). You can use [XmlExtensions.UseSetting](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSetting) along with this operation to apply different patches depending on which radio button is selected (see example). 

# Parameters
* `value`: The value that you are comparing.

* `string defaultCase = null`: If this is provided, then if there is no matching case, the case whose `value` node is the same as this node will be run. Otherwise if this is not provided, then none of the cases will be run when there is no match.

* `List<Case> cases`: The list of cases. Each case contains a value that will be compared to, and an `<apply>` node that contains all the operations that will be run if matched. In other words, whatever you place into `<value>` in `PatchByCase` will be compared to each of the `<value>` nodes in each `<li>`. The `<li>` node with a matching `<value>` will have its patches run.

# Example
Assume our menu has a [Setting.RadioButtons](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.RadioButtons) that assigns the values `option1`, `option2`, or `option3` to the key `radioKey`. If you want to apply different patches depending on what the user selected in the radio buttons, use this patch:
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
Read [Using SlateDefs as Memory](https://github.com/15adhami/XmlExtensions/wiki/Using-SlateDefs-as-Memory)](https://github.com/15adhami/XmlExtensions/wiki/Using-SlateDefs-as-memory) for another example.
