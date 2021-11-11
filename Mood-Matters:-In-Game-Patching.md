The final feature we will add to our mod is directly patching the DefDatabase after the user closes your settings menu. Having some knowledge on basic OOP principles would help, but is not required. It would be useful to have a decompiler such as ILSpy, or any other of your choice. Please read [Using DefDatabase Operations](https://github.com/15adhami/XmlExtensions/wiki/Using-DefDatabase-Operations) first.

If you read the reference for [SettingsMenuDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef), you will notice that there is a node called `<postCloseActions>`. In here you may place `Actions`, which are basically pieces of C# code you can write. XML Extensions comes with one pre-made called [Action.ApplyOperations](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Action.ApplyOperations) which allows you to run regular patch operations. For now, create a placeholder `postCloseActions` in your SettingsMenuDef:
```xml
<!--DefDatabase operations will be injected here-->
<postCloseActions>
</postCloseActions>
```