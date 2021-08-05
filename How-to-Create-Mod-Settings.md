One of the main features of `XmlExtensions` is the ability to easily create and use mod settings, just through XML. You can use these settings in your C# code as you normally would, but you can also use them in your patch operations! Let's take a look at an example to see how.

# Quick Example
Let's say that in your mod you are editing the cost of the recurve bow research project to be 500 via the following patch operation:

```xml
<Operation Class="PatchOperationReplace">
    <xpath>Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
    <value>
        <baseCost>500</baseCost>
    </value>
</Operation>
```

If you wanted to instead make the value a mod setting which the user can edit, you first need to tell the patch operation that you want to use a setting. You do this by changing the operation to this:
```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleMod</modId> <!--String that XML Extensions can identify your mod with-->
    <key>cost</key> <!--Name to identify the setting (only used internally, invisible to user)-->
    <defaultValue>500</defaultValue> <!--What you want the default value of the setting to be-->
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
            <value>
                <baseCost>{cost}</baseCost>
            </value>
        </Operation>
    </apply>
</Operation>
```
Next, you need to give the user a way to edit the setting via a settings menu. Add the following patch operation anywhere in your mod:
```xml
<Operation Class="XmlExtensions.CreateSettings">
    <modId>exampleMod</modId> <!--MUST be the same as the one entered earlier-->
    <label>Example Mod</label> <!-- This is what displays as your mod's name-->
    <settings> <!--This is where you define what settings are in the settings menu-->
        <li Class="XmlExtensions.Setting.Textbox"> <!--Can use any class from XmlExtensions.Setting-->
            <key>cost</key>
            <label>Recurve bow research cost</label>
        </li>
    </settings>
</Operation>
```
And that's it! Your patch operation is now using a mod setting that the user can edit. To add more settings to your mod, just use `XmlExtensions.UseSetting` whenever you want to use a setting in a patch operation, and create a way for the user to edit it by adding another setting to the `<settings>` list of `XmlExtensions.CreateSettings`. If you want to create a mod setting, but want to use it in your C# code rather than a patch operation, just simply call the function `XmlExtensions.XmlMod.GetSetting(string ModId, string key)`, it will return the value to you as a string.

All mod settings are located under the menu called "More Mod Settings" in the normal mod settings menu. From there, a different menu will appear with every mod that depends on XML Extensions for its mod settings. Whenever I figure out a way to make them appear in the normal mod settings menu, I will implement it.

Here is an image of every type of setting and how the menu looks like:

![Example_Settings](https://user-images.githubusercontent.com/35755361/128186953-072d4762-3886-4a33-b611-0fb89c18199f.png)

# Advanced Example
The example above is very basic, but there are more things you can do with these two patch operations. Check the documentation to see everything they can do.

If you use `XmlExtensions.CreateSettings` more than once with the same `modId`, then it will start appending settings to that menu. Below is an example of multiplying the hunger rate of every vegetarian animal by a user-configurable multiplier, where the user can pick a different value for every animal independently. It will even be automatically compatible with every mod that adds new animals.

The reason why `PatchOperationConditional` is needed, is because some animals inherit from a parent definition, and those parent definition don't have a `defName` we can access. Hares are one such animal. 

```xml
<Operation Class="XmlExtensions.ForEach">
    <xpath>/Defs/ThingDef/race[foodType="VegetarianRoughAnimal"]</xpath>
    <storeIn>DEF</storeIn>
    <apply>
	<Operation Class="PatchOperationConditional">
	    <xpath>{DEF}/defName</xpath>
	    <match Class="XmlExtensions.CreateVariable">
		<storeIn>defName</storeIn>
		<value>{DEF}/defName</value>
		<fromXml>true</fromXml>
		<apply>
		    <Operation Class="XmlExtensions.UseSetting">
			<modId>exampleMod</modId>
			<key>{defName}Multiplier</key>
		        <defaultValue>0.5</defaultValue>
			<apply>
		            <Operation Class="XmlExtensions.PatchOperationMath">
				<xpath>{DEF}/race/baseHungerRate</xpath>
				<value>{{defName}Multiplier}</value>
		                <operation>*</operation>
			    </Operation>
			</apply>
		    </Operation>
	            <Operation Class="XmlExtensions.CreateSettings">
			<modId>exampleMod</modId>
			<label>Exampkle Mod</label>
			<settings>
			    <li Class="XmlExtensions.Setting.Numeric">
				<key>{defName}Multiplier</key>
				<label>{defName} multiplier</label>
				<min>0</min>
			        <max>20</max>
			    </li>
		        </settings>
		    </Operation>
		</apply>
            </match>				
        </Operation>
    </apply>
</Operation>
```
