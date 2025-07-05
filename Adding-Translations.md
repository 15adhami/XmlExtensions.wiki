XML Extensions makes it very easy to add translation support to your mod settings window. It is highly recommended that you add translation support to your settings window, it is very easy and even if you don't plan on adding translations, other people can write translation patches for your mod. Below are the instructions for modders and translators:

# For Modders
As a modder, your job is very simple. First create the settings window however you want. After you are done, every setting that prints text to the screen can have another tag `<tKey>` added. This will be the translation key for that piece of text. Make sure it is unique, it might be good to prepend your modId to it. However, `tKey` **cannot** contain **any** periods, you can simply replace with underscores instead if needed. The SettingsMenuDef itself also has a `<tKey>` node, in order to translate the mod name. In addition, any setting that has a tooltip has another tag called `<tKeyTip>` with a similar purpose (these are not listed in the reference to avoid bloating). Here is adding translation support to the example mod settings window given at the bottom of [How to Create Mod Settings](https://github.com/15adhami/XmlExtensions/wiki/How-to-Create-Mod-Settings):
```xml
<XmlExtensions.SettingsMenuDef>
    <modId>exampleMod</modId>
    <label>Example Mod</label>
    <tKey>exampleMod_title</tKey>
    <settings>
	<li Class="XmlExtensions.Setting.Text">
	    <text>Example Mod</text>
	    <font>Medium</font>
	    <anchor>Middle</anchor>
            <tKey>exampleMod_title</tKey>
	</li>
	<li Class="XmlExtensions.Setting.GapLine"/>
	<li Class="XmlExtensions.Setting.SetColor">
	    <color>(255,255,0)</color>
	</li>
	<li Class="XmlExtensions.Setting.Text">
	    <text>You can change the color of anything</text>
	    <anchor>Middle</anchor>
            <tKey>exampleMod_text1</tKey>
	</li>
	<li Class="XmlExtensions.Setting.Slider">
	    <key>testFloat</key>
	    <defaultValue>1.5</defaultValue>
	    <label>Selected value: {testFloat}</label>
	    <min>0</min>
	    <max>6</max>
            <tKey>exampleMod_sliderText</tKey>
	</li>
	<li Class="XmlExtensions.Setting.SetColor"/>
	<li Class="XmlExtensions.Setting.SplitColumn">
	    <leftCol>					
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkbox1</key>
	            <label>Checkbox 1</label>
		    <defaultValue>true</defaultValue>
                    <tKey>exampleMod_checkbox1</tKey>
                    <tooltip>Example tooltip</tooltip>
                    <tKeyTip>exampleMod_exampleTooltip</tKeyTip>
		</li>
		<li Class="XmlExtensions.Setting.Checkbox">
		    <key>checkbox2</key>
		    <label>Checkbox 2</label>
		    <defaultValue>false</defaultValue>
                    <tKey>exampleMod_checkbox2</tKey>
                    <tooltip>Example tooltip2</tooltip>
                    <tKeyTip>exampleMod_exampleTooltip2</tKeyTip>
		</li>
	    </leftCol>
	    <rightCol>
		<li Class="XmlExtensions.Setting.Textbox">
		    <key>text1</key>
		    <label>Textbox 1</label>
		    <defaultValue>some text</defaultValue>
                    <tKey>exampleMod_textbox1</tKey>
		</li>
		<li Class="XmlExtensions.Setting.Textbox">
		    <key>text2</key>
		    <label>Textbox 2</label>
		    <defaultValue>more text</defaultValue>
                    <tKey>exampleMod_textbox2</tKey>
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
                    <tKey>exampleMod_button1</tKey>
		</li>
		<li>
		    <label>Option 2</label>
		    <value>2</value>
                    <tKey>exampleMod_button2</tKey>
		</li>
	    </buttons>
	</li>
	<li Class="XmlExtensions.Setting.ResetSettings"/>
    </settings>
</XmlExtensions.SettingsMenuDef>
```

As another reminder, **make sure your tKey and tKeyTip values are all unique from any possible other mod's keys, and you must not use any periods**. 

You do not need to create a translation file for your own native language.

# For Translators
XML Extensions makes the job for the translator exactly the same as if they were translating a normal keyed mod. For example, in `Example Mod/Languages/Spanish/Keyed` there should be an XML file that contains the translated keys:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<LanguageData>
    <exampleMod_title>Translated title here</exampleMod_title>
    <!--All translated keys here-->
</LanguageData>
```

It is also possible to simply use patch operations to edit the menu however you like as well, if the mod author failed to provide tKeys.