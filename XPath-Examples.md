XPath is very powerful by itself, and you may not need to use some of XML Extension's patch operations in some cases if you can think of a smarter XPath. In addition, using better XPath's can potentially make patches run faster.

Here is a list of XPaths that might be useful as a reference. These are some of the more useful features that can be applied to RimWorld, but XPath has even more features than what is listed here.

* `/Defs/ThingDef/plant`: Returns the `<plant>` node of every ThingDef that has one.

* `/Defs/ThingDef[defName="Plant_Healroot"]/plant`: Returns the `<plant>` node of the healroot plant. You should think of `[]` as a way to "filter". This xpath is saying to filter out all ThingDef nodes that has a child node whose inner value is "Plant_Healroot", defNames should be unique, so this should return a singular node.

* `/Defs/ThingDef[@Name="BaseWeapon"]/statBases`: You can filter by attribute by putting an `@` in front of it. Useful for patching Abstract defs.

* `/Defs/ResearchProjectDef[techLevel="Neolithic"]/baseCost`: Returns the `<baseCost>` node of the ResearchProjectDef of all Neolithic level research. We can filter by any child node, not just defName.

* `/Defs/ResearchProjectDef[defName="FlatscreenTelevision"]/prerequisites/li[2]`: Returns the second list element node of `<prerequisites>` in the ResearchProjectDef of FlatscreenTelevision. We can select elements in a list by specifying its index in brackets; xpath is 1-indexed.

* `/Defs/ResearchProjectDef[defName="FlatscreenTelevision"]/prerequisites/li[text()="MicroelectronicsBasics"]`: We can also filter by the current node's inner text by using `text()`. This has the benefit of being more compatible than the previous example because it is possible that another mod added/removed some prerequisites to this research, and the one we care about is no longer the second one.

* * More examples of ways to access list items: `li[first()]` selects first item. `li[last()]` selects last item. `li[last()-1]` selects second to last item. `li[position()<4]` selects the first 3 items.

* `/Defs/ResearchProjectDef[prerequisites]`: Selects all ResearchProjectDef nodes that have a child node `<prerequisites>`. You can check for the existence of specific child nodes. Can also check for existence of attributes (`[@SomeAttribute]`).

* `/Defs/ResearchProjectDef[baseCost>2500]`: Selects all ResearchProjectDef nodes that have a base cost greater than 2500.

* `/Defs/ResearchProjectDef[defName="FlatscreenTelevision"]/*`: Selects all child nodes of the research project. This character is used a wildcard character.

* `/Defs/ResearchProjectDef[baseCost>700 and techLevel="Neolithic"]`: Can use `and` or `or` in the filters.

* `/Defs/ResearchProjectDef[techLevel="Neolithic"] | /Defs/ResearchProjectDef[baseCost=500]`: You can use multiple xpaths by using `|`.

* `/Defs/ResearchProjectDef/baseCost[text()>3200]/..`: You can use `..` to go back up to the parent node. We went down to filter the baseCost, but are now back up to the `<ResearchProjectDef>` node. You may then use `/` and continue your xpath if needed.

* `/Defs/ThingDef[defName="someDef"]//li`: This selects every `<li>` node from the ThingDef with defName "someDef", even if its a child of a child, etc. The `//` character means to search for all nodes within the current node.

* `/Defs/ResearchProjectDef/baseCost[not(text()>3200)]`: not() simply negates the filter's results.