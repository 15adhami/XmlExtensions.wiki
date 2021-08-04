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
    <modId>exampleMod</modId>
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

# More Examples
The example above is very basic, but there are more things you can do with these two patch operations. Check the their documentation to see everything they can do. Below is a list of some more advanced examples.

```xml
<Operation Class="XmlExtensions.CreateSettings">
    <modId>newBalance</modId>
    <label>New Balance</label>
    <defaultSpacing>0</defaultSpacing>
    <settings>
	<li Class="XmlExtensions.Setting.IntAdjuster">
	    <key>testInt</key>
	    <label>this is label for IntAdjuster</label>
	    <min>1</min>
	    <countChange>2</countChange>
	</li>
	<li Class="XmlExtensions.Setting.Range">
	    <key>testRange</key>
	    <label>this is label for range</label>
	    <min>0</min>
	    <max>6</max>
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>testFloat</key>
	    <label>this is label for slider</label>
	    <min>0</min>
	    <max>6</max>
	</li>
	<li Class="XmlExtensions.Setting.IntEntry">
	    <key>testInt</key>
	    <label>this is label for IntEntry</label>
	    <multiplier>1</multiplier>
	</li>
	<li Class="XmlExtensions.Setting.IntAdjuster">
	    <key>testInt</key>
	    <label>this is label for IntAdjuster</label>
	    <min>1</min>
	    <countChange>2</countChange>
	</li>			
	<li Class="XmlExtensions.Setting.Numeric">
	    <key>testFloat</key>
	    <label>this is label for Numeric</label>
	    <min>0</min>
	    <max>6</max>
	</li>	
        <li Class="XmlExtensions.Setting.Textbox">
	    <key>testInt</key>
	    <label>this is label for Textbox</label>
	</li>
	<li Class="XmlExtensions.Setting.Gap">
	    <spacing>50</spacing>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>this is label for Text</text>
	</li>
	<li Class="XmlExtensions.Setting.Checkbox">
	    <key>testBool</key>
	    <label>this is label for Checkbox</label>
	    <tooltip>tip for bool</tooltip>
	</li>
	<li Class="XmlExtensions.Setting.ResetSettings">
	</li>
    </settings>
</Operation>
```
