You can find as many examples as you want by going on the Workshop and searching for "XML Extensions" (keep the quotation marks in the search query).

Here are some more examples:

* [EPOE-Forked](https://github.com/15adhami/XmlExtensions/wiki/More-Menu-Examples#epoe-forked)
* [Difficulty Presets](https://github.com/15adhami/XmlExtensions/wiki/More-Menu-Examples#difficulty-presets)

# EPOE-Forked
Written by [Tarojun](https://steamcommunity.com/profiles/76561198081826339/myworkshopfiles/), this is the SettingsMenuDef that creates [EPOE-Forked](https://steamcommunity.com/sharedfiles/filedetails/?id=1949064302)'s mod setting menu:
![image](https://user-images.githubusercontent.com/35755361/130187119-1da0f0c2-fc10-4c31-b7e9-427211716273.png)

```xml
<XmlExtensions.SettingsMenuDef>
    <modId>vat.epoeforked</modId>
    <label>EPOE-Forked</label>
    <settings>
        <li Class="XmlExtensions.Setting.Text">
	    <text>Production methods:</text>
            <tKey>vat_epoeforked_craftingmethod</tKey>
	</li>
	<li Class="XmlExtensions.Setting.RadioButtons">
	    <key>CraftingMethod</key>
	    <defaultValue>0</defaultValue>
	    <buttons>
	        <li>
		    <label>Normal crafting method</label>
		    <tKey>vat_epoeforked_normalcraft</tKey>
		    <value>0</value>
		</li>
		<li>
		    <label>Allow direct crafting</label>
		    <tKey>vat_epoeforked_allowdirect</tKey>
		    <value>1</value>
		</li>
		<li>
		    <label>Direct crafting only</label>
		    <tKey>vat_epoeforked_directonly</tKey>
		    <value>2</value>
		</li>
	    </buttons>
	</li>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>RemoveWorkbench</key>
	    <defaultValue>false</defaultValue>
            <label>Remove workbench</label>
	    <tKey>vat_epoeforked_RemoveWorkbench</tKey>
	    <tooltip>Moves all recipes back to vanilla workbenches, existing workbenches of this 
                     mod will remain usable but no longer buildable.</tooltip>
	    <tKeyTip>vat_epoeforked_RemoveWorkbenchTip</tKeyTip>
        </li>
	<li Class="XmlExtensions.Setting.GapLine" />
	<li Class="XmlExtensions.Setting.Text">
	    <text>Textures and sprites</text>
	    <tKey>vat_epoeforked_TextureSpritesTitle</tKey>
	</li>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>EPOETextures</key>
	    <defaultValue>false</defaultValue>
            <label>Use vanilla item textures for artifical body parts?</label>
	    <tKey>vat_epoeforked_VanillaItemTextures</tKey>
	    <tooltip>Disables EPOE-Forked's textures and revert to vanilla. If you use texture
                     packs for these, ignore this setting.</tooltip>
	    <tKeyTip>vat_epoeforked_VanillaItemTexturesTip</tKeyTip>
        </li>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>VanillaVersionHediffWounds</key>
	    <defaultValue>false</defaultValue>
            <label>Use vanilla textures for bionic eyes for the face?</label>
	    <tKey>vat_epoeforked_VanillaBionicEyesFace</tKey>
	    <tooltip>The affected eyes are bionic (vanilla), archotech (vanilla), advanced bionic
                     and tactical bionic eye.</tooltip>
	    <tKeyTip>vat_epoeforked_VanillaBionicEyesFaceTip</tKeyTip>
        </li>
	<li Class="XmlExtensions.Setting.GapLine" />
	<li Class="XmlExtensions.Setting.Text">
	    <text>Experimental features</text>
	    <tKey>vat_epoeforked_experimental</tKey>
	</li>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>LegacyMode</key>
	    <defaultValue>false</defaultValue>
            <label>Legacy mode</label>
	    <tKey>vat_epoeforked_LegacyMode</tKey>
	    <tooltip>Legacy version for the production and material cost. Newer updates may
                     make some features feel increasingly inconsistent with legacy version.</tooltip>
	    <tKeyTip>vat_epoeforked_LegacyModeTip</tKeyTip>
        </li>
        <li Class="XmlExtensions.Setting.Checkbox">
            <key>OriginalEPOE</key>
	    <defaultValue>true</defaultValue>
            <label>Original EPOE migration mode</label>
	    <tKey>vat_epoeforked_EPOEMigration</tKey>
	    <tooltip>Old prosthetic workbench will exist in the game for destroying to obtain and
                     convert into the correct workbenches. Disable this once migration is complete.</tooltip>
	    <tKeyTip>vat_epoeforked_EPOEMigrationTip</tKeyTip>
	</li>
	<li Class="XmlExtensions.Setting.GapLine" />
	<li Class="XmlExtensions.Setting.ResetSettings">
	    <label>Reset settings</label>
	    <tKey>vat_epoeforked_ResetSettings</tKey>
	</li>
	<li Class="XmlExtensions.Setting.GapLine" />
	<li Class="XmlExtensions.Setting.Text">
	    <text>Restarting game is required to apply any changes.</text>
	    <tKey>vat_epoeforked_ResetToApplyReminder</tKey>
	</li>
    </settings>
</XmlExtensions.SettingsMenuDef>
```

# Difficulty Presets
Created by Imranfish, this is the settings menu of Difficulty Presets:
![image](https://user-images.githubusercontent.com/35755361/132094403-66435204-5f03-43da-a642-8f531db752f5.png)

There are also buttons to reset each difficulty individually:
![image](https://user-images.githubusercontent.com/35755361/132094433-65a9c9b3-f2c6-47d4-94f9-1ef748e3cfd2.png)