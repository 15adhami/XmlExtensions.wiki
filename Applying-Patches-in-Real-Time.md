Using the DefDatabase operations, it is possible to write patch operations that can be applied mid-game! These operations all edit the DefDatabase directly rather than editing the XML document during game startup. This means you can patch things you normally couldn't patch with just XML, such as generated Defs like neurotrainers. 

The way that these operations work is that when you call them in your patches, they will be added to a queue instead. After the game finishes booting, all of the queued patches will be applied on the DefDatabase. Because you are editing objects in the DefDatabase rather than an XML document, using xpath is no longer possible. Instead, another system that uses a different type of paths called `objPaths` will be used instead. These paths are less powerful than xpath, but allow you to search through objects in memory instead. Let's look at an example:

# Basic example
Let's begin by just printing the range value of the Stun AbilityDef, but directly from the DefDatabase. We will use `XmlExtensions.DefDatabaseLog` for this. Normally to do this, you would use `XmlExtensions.CreateVariable` and put the xpath of the node as an input. This is what it would like in this case instead:
```xml
<Operation Class="XmlExtensions.DefDatabaseLog">
    <defType>AbilityDef</defType> <!--The type of Def-->
    <defName>Stun</defName> <!--The defName-->
    <objPath>verbProperties/range</objPath> <!--The objPath to the object-->
</Operation>
```
The objPath here points to the `range` object in the `verbProperties` object that is contained in the Def. In this case, range is an object of Type `float`. The `verbProperties` object is of a Type that is defined by RimWorld. In this case, the objPath is basically identical to the xpath you would need to write, except that the defName and defType are separate. In these types of cases where the objects are just simple objects, the objPath is essentially identical.

# objPath Syntax
In the cases where you need to access a list or if an object has a custom XML loader, then the objPath might not be the same as how xpath works. It is important to remember that you are accessing objects in memory and not an XML document, so you are no longer searching through nodes. Let's cover how objPath syntax works.

* Every '/' character in an objPath means that you want to search another object. So in the above example, the objPath `verbProperties/range` means to look into the object named "verbProperties", then the '/' character is next, which means we want to look deeper. The next element is `range`, which means to look for the object named "range".

* Use brackets `[]` to pick from list elements. Pretend that we want to print some list named `listObject`, and that we want to access the 3rd element of the list. We would put `listObject/[3]/` to represent that. This is saying to select the object named `listObject`, then select the object at index 3. objPaths are 1-indexed, just like xpath. It possible to filter using the Class of an object as well, for example, `listObject/[@Class="ClassNameHere"]`. You can also select an object that has a particular sub-object. For example, `listObject/[objA/objB="someValue"]`. You MUST place the quotation marks after the equals sign. Finally it is possible to nest these in order to filter deeper, just like as in xpath.