```cs
public abstract class ActionContainer
{
    // Add any fields that you would like    

    protected virtual bool ApplyAction();
}
```
# Description
`XmlExtensions.Action.ActionContainer` is a class that you may override in order to add C# actions to your menu, or to run C# during the patching phase. You may override the `ApplyAction()` method and run any code you would like.

You can add as many fields as you want, which you may then give values in the XML. This allows you to create input parameters for yourself.

# Example
Look at KeyedAction for a full example.