```cs
public abstract class ActionContainer
{
    object output = null;
    // Add any more fields that you would like    

    protected virtual bool ApplyAction();
}
```
# Description
`XmlExtensions.Action.ActionContainer` is a class that you may inherit from in order to add C# actions to your menu, or to run C# during the patching phase. You may override the `ApplyAction()` method and run any code you would like.

You can add as many fields as you want, which you may then give values in the XML. This allows you to create input parameters for yourself.

The `output` field is used in the [XmlExtensions.ApplyAction](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ApplyAction) patch operation. You may set this field to any non-null value, and it will be used by the patch operation. Otherwise, ignore this field completely.

# Example
Look at KeyedAction for a full example.