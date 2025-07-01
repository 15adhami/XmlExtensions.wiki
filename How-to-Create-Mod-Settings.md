One of the main features of XML Extensions is the ability to easily create and use mod settings, just through XML. You can use these settings in your C# code as you normally would, but you can also use them in your patch operations! Creating settings is done in two parts: Using the settings in your patches via [XmlExtensions.UseSetting](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.UseSetting), and creating a [SettingsMenuDef](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.SettingsMenuDef). Components to create a settings menu are located under "Setting" in the reference. Let's take a look at an example to learn how to make a menu.

### Contents:
* [Quick Example](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#quick-example)
* [Toggleable Patch](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#toggleable-patch)
* [Dynamically Edit Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#dynamically-edit-settings)
* [Another Example](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings#another-example)

# Quick Example
Let's say that in your mod you are editing the cost of the recurve bow research project to be 500 via the following patch operation:

```xml
<Operation Class="PatchOperationReplace">
    <xpath>/Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
    <value>
        <baseCost>500</baseCost>
    </value>
</Operation>
```

If you wanted to instead make the value a mod setting which the user can edit, you first need to tell the patch operation that you want to use a setting. You do this by changing the operation to this:
```xml
<Operation Class="XmlExtensions.UseSetting">
    <modId>exampleMod</modId> <!--String that XML Extensions can identify your mod with (use your PackageID)-->
    <key>cost</key> <!--Key to identify the setting (only used internally, invisible to user)-->
    <defaultValue>500</defaultValue> <!--What you want the default value of the setting to be-->
    <apply>
        <Operation Class="PatchOperationReplace">
            <xpath>/Defs/ResearchProjectDef[defName="RecurveBow"]/baseCost</xpath>
            <value>
                <baseCost>{cost}</baseCost> <!--Use the setting's value-->
            </value>
        </Operation>
    </apply>
</Operation>
```
Next, you need to give the user a way to edit the setting via a settings menu. Add the following SettingsMenuDef to the `/Defs` folder of your mod:
```xml
<XmlExtensions.SettingsMenuDef>
    <defName>exampleMod</defName> <!--Can be anything unique with no periods-->
    <modId>exampleMod</modId> <!--MUST be the same as the one entered earlier-->    
    <label>Example Mod</label> <!-- This is what displays as your mod's name-->    
    <settings> <!--This is where you define what settings are in the settings menu-->
        <li Class="XmlExtensions.Setting.Textbox"> <!--Can use any class from XmlExtensions.Setting-->
            <key>cost</key>
            <label>Recurve bow research cost</label>
            <defaultValue>500</defaultValue> <!--Can generally skip, but good to include again to avoid possible bugs-->
        </li>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
And that's it! Your patch operation is now using a mod setting that the user can edit. The `defName` parameter is required of every Def, so you may pick it to be anything you want. Usually your modId but with no periods is enough. To add more settings to your mod, just use `XmlExtensions.UseSetting` whenever you want to use a setting in a patch operation, then create a way for the user to edit it by adding another setting to the `<settings>` list of your SettingsMenuDef. If you want to use a setting in your C# code rather than in a patch operation, just simply call the function `XmlExtensions.SettingsManager.GetSetting(string ModId, string key)`, it will return the value to you as a string.

To help you with designing your menu, every setting as another tag called `<showDimensions>` that when set to `true`, shows you exactly how large the setting is.

In addition, it is highly recommend that after finishing writing your settings menu that you add translation support to it; it is very quick and even if you don't plan on adding translations yourself, other people can make translation patches for you.

All mod settings are located under the menu called "More Mod Settings" which is located under the normal "Mod Settings" button.

Lastly, make sure that your modId is unique from all other mod's. Usually the best choice is something similar to: steamname.modname or steamname_modname.

### Basic Settings
XML Extensions has many settings for you to use in your menu. It is possible to create very complex-looking menus by using all the settings. But in order to just quickly make a simple settings menu, these are the main ones that will be the most useful to you:

1. [Setting.Checkbox](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Checkbox): Makes a checkbox that gives a boolean `true` or `false` value to the key.
2. [Setting.Slider](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Slider) and [Setting.Numeric](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Numeric): Used for numeric input. Can be set to a float or an integer value.
3. [Setting.RadioButtons](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.RadioButtons): Display a list of radio buttons to allow the user to pick one out of several options.
4. [Setting.Text](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Text): Display text to the menu.
5. [Setting.Gap](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Gap) and [Setting.GapLine](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.GapLine): These simply create a gap, or create a gap with a line through it.
6. [Setting.ResetSettings](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.ResetSettings): Creates a button that when pressed, resets all settings to default. Put at the bottom of your menu usually.
7. [Setting.SplitColumn](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.SplitColumn): Allows you to place settings adjacent to each other. This alone is enough to allow you to place any setting anywhere you want (you can nest settings).
8. [Setting.MiddleColumn](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.MiddleColumn): Useful if you are making a simple menu and don't need a full-sized menu.

All possible menu components are located under "Setting" in the reference.

# Toggleable Patch
Using [XmlExtensions.OptionalPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.OptionalPatch), it is possible to make toggleable patches. Here is an example of patching if an option is true.
```xml
<!--Add to Patches folder-->
<Operation Class="XmlExtensions.OptionalPatch">
    <modId>exampleMod</modId>
    <key>toggle</key>
    <!--By default, apply the patch-->
    <defaultValue>true</defaultValue>
    <caseTrue>
        <Operation Class="SomePatchOperation">
        </Operation>
        <!--As many operations as you want-->
    </caseTrue>
</Operation>

<!--Add to Defs folder-->
<XmlExtensions.SettingsMenuDef>
    <defName>exampleMod</defName>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>toggle</key>
            <label>Apply patch?</label>
            <defaultValue>true</defaultValue>
        </li>
    </settings>
</XmlExtensions.SettingsMenuDef>
```

# Dynamically Edit Settings
Because the settings menus are stored as normal Defs, you may apply patches to them. Using the patches from XML Extensions, it is possible to create fairly complex settings menus that are also very mod-compatible. You can use [ForEach](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.ForEach), for example, to automatically add settings for every AbilityDef.

In this example, we will display the text "Royalty active" above the "Reset Settings" button if the DLC is currently active:
```xml
<Operation Class="XmlExtensions.FindMod">
    <mods>
        <li>Royalty</li>
    </mods>
    <caseTrue>
        <Operation Class="PatchOperationInsert">
            <xpath>/Defs/XmlExtensions.SettingsMenuDef[modId="exampleMod"]/settings/li[@Class="XmlExtensions.Setting.ResetSettings"]</xpath>
            <order>Prepend</order>
            <value>
                <li Class="XmlExtensions.Setting.Text">
                    <text>Royalty active</text>
                    <anchor>Middle</anchor>
                </li>
            </value>
        </Operation>
    </caseTrue>
</Operation>
```
In order to help with referencing specific settings within xpath, every `Setting` has a node called `<tag>` which does nothing but simply hold a string. You may use this in your xpaths (see [Using SlateDefs to Store Values](https://github.com/15adhami/XmlExtensions/wiki/Using-SlateDefs-to-Store-Values) for an example use, it appears in the second XML code block).

There is also another setting called [Setting.Group](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.Setting.Group) whose purpose is to help you reference a group of settings in xpath.

[PatchOperationSortList](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.PatchOperationSortList) is useful for sorting settings after they have been dynamically added.

# Another Example
Here is an image of a mod settings window and the xml code required to produce it:

![image](https://user-images.githubusercontent.com/35755361/129745636-5bc251ad-6b3d-47e5-ad07-394490b270a4.png)
```xml
<XmlExtensions.SettingsMenuDef>
    <defName>exampleMod</defName>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>Example Mod</text>
	    <font>Medium</font>
	    <anchor>Middle</anchor>
	</li>
	<li Class="XmlExtensions.Setting.GapLine"/>
	<li Class="XmlExtensions.Setting.SetColor">
	    <color>(255,255,0)</color>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>You can change the color of anything</text>
	    <anchor>Middle</anchor>
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>testFloat</key>
	    <defaultValue>1.5</defaultValue>
	    <label>Selected value: {testFloat}</label>
	    <min>0</min>
	    <max>6</max>
	</li>
	<li Class="XmlExtensions.Setting.SetColor"/>
	<li Class="XmlExtensions.Setting.SplitColumn">
	    <leftCol>					
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkbox1</key>
	            <label>Checkbox 1</label>
		    <defaultValue>true</defaultValue>
                    <tooltip>Example tooltip</tooltip>
		</li>
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkbox2</key>
		    <label>Checkbox 2</label>
		    <defaultValue>false</defaultValue>
                    <tooltip>Example tooltip2</tooltip>
		</li>
	    </leftCol>
	    <rightCol>
		<li Class="XmlExtensions.Setting.Textbox">
		    <key>text1</key>
		    <label>Textbox 1</label>
		    <defaultValue>some text</defaultValue>
		</li>
		<li Class="XmlExtensions.Setting.Textbox">
		    <key>text2</key>
		    <label>Textbox 2</label>
		    <defaultValue>more text</defaultValue>
		</li>
	    </rightCol>
	</li>
	<li Class="XmlExtensions.Setting.Gap"/>
	<li Class="XmlExtensions.Setting.RadioButtons">
	    <key>testStr</key>
	    <defaultValue>1</defaultValue>
	    <buttons>
		<li>
		    <label>Option 1</label>
		    <value>1</value>
		</li>
		<li>
		    <label>Option 2</label>
		    <value>2</value>
		</li>
	    </buttons>
	</li>
	<li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```
