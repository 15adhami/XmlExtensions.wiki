```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAddDef">
    <value>
        <!--Defs here-->
    </value>
</Operation>
```
# Description
`XmlExtensions.DefDatabaseOperationAddDef` is a patch operation that adds a new Def directly to the DefDatabase.

# Parameters

* `XmlContainer value`: The Defs that you want to add. You may place multiple Defs here.

# Example
Here is an example of adding a new SettingsMenuDef to the DefDatabase:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationAddDef">
    <value>
	<XmlExtensions.SettingsMenuDef>
	    <label>New Menu</label>
	    <defName>ExampleNewMenu</defName>
	    <modId>examplename.examplemod</modId>
	    <settings/>
	</XmlExtensions.SettingsMenuDef>
    </value>
</Operation>
```