```xml
<Operation Class="XmlExtensions.ApplyActions">
    <actions>
        <li Class="SomeAction">
        </li>
    </actions>
    <storeIn>default = null</storeIn>
    <apply>
        default = null
    </apply>
</Operation>
```
# Description
`XmlExtensions.ApplyActions` is a patch operation that allows you to apply any Action. If the Action has an output, then it will be stored in `storeIn`, and the patches in `apply` will be run, otherwise only the Action will be run.

This is used if you want to run C# code during the patching phase. You must implement a class that inherits from [ActionContainer](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.ActionContainer).

# Parameters
* `List<ActionContainer> actions`: The actions that will be run. Remember to prepend your namespace.

* `string storeIn`: This is name of the variable that the output of `action` will be stored in. May be skipped if the Action does not output anything.

* `XmlContainer apply`: All occurrences of the variable will be replaced by the value this operation returned. Then every operation defined in this container is applied. May be skipped if the Action does not output anything.