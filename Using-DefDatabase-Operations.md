Using the DefDatabase operations, it is possible to write patch operations that can be applied at any time! These operations allow you to edit the DefDatabase directly rather than editing the XML document during game startup. This means you can patch things you normally couldn't patch with just XML, such as generated Defs like neurotrainers or meats. 

The way that these operations work is that when you call them in your patches, they will be added to a queue instead. After the game finishes booting, all of the queued patches will be applied on the DefDatabase. If a DefDatabase operation is called while the game is already running (either through C# or through your settings menu), then the operation will be applied immediately. Because you are editing objects in the DefDatabase rather than an XML document, using xpath is no longer possible. Instead, another system that uses a different type of paths called `objPaths` will be used instead. These paths are less powerful than xpath, but allow you to search through objects in memory instead. Let's look at an example:

# Basic example
Let's begin by just printing the range value of the Stun AbilityDef, but directly from the DefDatabase. We will use `XmlExtensions.DefDatabaseLog` for this. Normally to do this, you would use `XmlExtensions.Log` and put the xpath of the node as an input. This is what it would like using DefDatabase operations instead:
```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <objPath>AbilityDef/[defName="Stun"]/verbProperties/range</objPath> <!--The objPath to the object-->
</Operation>
```
The objPath here is saying to look through the AbilityDefs, pick the one whose defName is "Stun", search into the verbProperties object, then search the range object. In this case, the objPath is basically identical to the xpath you would need to write, except that a "/" needs to be inserted between the defType and defName. In these types of cases where the objects are just simple objects and you are accessing a specific Def, the objPath and xpath are almost identical.

# objPath Syntax
In the cases where you need to access a list or if an object has a custom XML loader, then the objPath might not be the same as how xpath works. It is important to remember that you are accessing objects in memory and not an XML document, so you are no longer searching through nodes. Let's cover how objPath syntax works.

* Every '/' character in an objPath means that you want to search another object from within the current accessed object. You should think of it similar to the '.' character in programming, it means you want to access a member/method of an object. So in the above example, the portion of the objPath `verbProperties/range` means to look into the object named "verbProperties", then the '/' character is next, which means we want to look for an object inside this one. The next element in the objPath is `range`, which means to look for the object named "range" from within the "verbProperties" object. We can continue this logic, continually looking another object deeper for each time a '/' appears. You stop the objPath when you reach the object you are searching for, or when the object is a List, in which case you can filter elements from a list.

* After you encounter a list in your objPath, you must filter elements from it. An example is that start of every objPath, where you must pick a specific Def from the list of all ThingDefs, for example. In the objPath `ThingDef/[defName="SomeDef"]/...`, We start off with the component `ThingDef`, this will return the list of all ThingDefs. We want to select another object (in this case, the specific ThingDef), so we type "/", and must now filter from the list. Similar to xpath, you may enter another objPath in here, and specify that the object must equal some value. In this example, we are saying to pick the ThingDef which contains a field named "defName" and whose value is "SomeDef".
* * One difference in objPath is that you do not need to write "li" in front of the brackets, since there are no named nodes as this is not an XML document.
* * It is also possible to pick an element directly using an index; we would put `listObject/[3]` for example. objPaths are 1-indexed, just like xpath.
* * It is possible to filter using the class of an object as well, for example, `listObject/[@Class="ClassNameHere"]`.
* * You can also select an object that has a particular sub-object. For example, `listObject/[objA/objB="someValue"]` (this is what we did in the previous example to pick the AbilityDef, with objA=defName and no objB). You MUST place the quotation marks after the equals sign.
* * You can use "*" to denote that you want to select all elements from the list. For example, selecting all AbilityDefs: `AbilityDef/*` (no "[]" needed).

These are currently all the features supported by objPath. It is very basic, but it is powerful enough to allow you to edit the objects you need.

# Dealing With Custom XML Loading
Some objects are not as they appear in the XML, and use a custom XML loader. When they get placed into the DefDatabase, the internal object structure might be completely different from how you see it in the XML. In these cases you must use a decompiler such ILSpy or dnSpy to see how to write your objPath. Usually it isn't too difficult, but there might be some cases where you have to know how to read basic C#. Let's look at an example of such an objPath. Consider the `<statBases>` node of the Stun AbilityDef:
```xml
<statBases>
    <Ability_EntropyGain>12</Ability_EntropyGain>
    <Ability_PsyfocusCost>0.01</Ability_PsyfocusCost>
    <Ability_Duration>3</Ability_Duration>
</statBases>
```
Assume we want to set the Ability_EntropyGain to 16. The xpath for this would simply be `statBases/Ability_EntropyGain`, as those are the name of the nodes. However, let's look at how statBases is really defined within the AbilityDef Class (use a decompiler):
```cs
public List<StatModifier> statBases;
```
We see that is actually a list of objects of Type `StatModifier`, it is not an object that simply contains other objects. Now we need to look at how the `StatModifier` Class is defined to see its custom XML loader:
```cs
public StatDef stat;
public float value;

public void LoadDataFromXmlCustom(XmlNode xmlRoot)
{
    DirectXmlCrossRefLoader.RegisterObjectWantsCrossRef(this, "stat", xmlRoot.Name);
    value = ParseHelper.FromString<float>(xmlRoot.FirstChild.Value);
}
```
So we see that each `StatModifier` object contains a StatDef named `stat`, which is taken from the name of the XML node. So essentially, from the list of StatModifiers, we want to select the StatModifier whose `stat` object (which is a StatDef) is Ability_EntropyGain. We can choose the StatDef we want by checking its defName.

Combining this altogether, we get the objPath: `statBases/[stat/defName="Ability_EntropyGain"]`; this will select the specific StatModifier from the list. What this objPath does is starting from the statBases object (which is a list), we want to select the element whose `stat` object (which is a StatDef!) has a defName of "Ability_EntropyGain".

From here, we want to edit the `value` object, so we get the new objPath: `statBases/[stat/defName="Ability_EntropyGain"]/value`. We can now place this into `XmlExtensions.DefDatabaseOperationReplace`:
```xml
<Operation Class="XmlExtensions.DefDatabaseOperationReplace">
    <objPath>AbilityDef/[defName="Stun"]/statBases/[stat/defName="Ability_EntropyGain"]/value</objPath>
    <value>
        <val>16</val> <!--The name of the node doesn't matter, only the inner text will be parsed-->
    </value>
</Operation>
```