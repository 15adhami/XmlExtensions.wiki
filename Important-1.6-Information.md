In order to prepare for the 1.6 update, many parts of the code have been rewritten and many new features have been added. There are many new changes and features, and it may be hard to find all the changes. This page will summarize the most important changes that have been added for the 1.6 version, so you may quickly learn what is new, but there have been many more changes not included here.

Please get in touch with me (through steam comments or over Discord) if you find a bug or have a suggestion, even if it is minor.

# Refactoring

* Major code refactor: Refactored almost the entire mod. Removed 40% of the codebase and re-wrote a large portion of the remainder. This mod previously patched the XML loader of RimWorld, which lead to compatibility issues with mods such as HAR, and would sometimes lead to errors. I removed all Harmony patches that affect the loader, so the mod is now just PatchOperations and UI code. It is very lightweight now and there should no longer be compatibility or stability issues.

* Vanilla Mod Settings: Mod settings are now in the vanilla mod settings menu. The legacy menu is still available in the XML Extensions settings. The way this works is that XML Extensions will emit a Mod class for your mod during runtime, so that RimWorld will treat your mod as a C# mod. This is highly compatible and will even work with mods that create custom mod options menus.

* Removed advanced debugging and patch analyzer: Because XML Extensions no longer patches the loader, I removed the advanced debugging mode and the patch analyzer. I am not sure if anyone used these either way, but removing them greatly helps with maintenance. 

# Additions

* Added [HybridPatch](https://github.com/15adhami/XmlExtensions/wiki/XmlExtensions.HybridPatch), a very powerful and flexible patch operation that generalizes and supersedes many other operations by allowing you to define mixed behavior for individual nodes. Reduces patch count, is faster, and allows for more complex and nuanced patching.

* Added Color settings: Added `Setting.ColorEntry`, `Setting.ColorPanel`, `Setting.ColorWheel`, and `Setting.DrawColor`. They are used to get a color value from the user. `Setting.SetColor` can now accept keys to dynamically change colors.

* Added many more actions: `Action.DisplayWindow`, `Action.OpenURL`, `Action.ResetSettings`, `Action.SetActiveMenu`, and `Action.Log`. Actions can now be applied in many more places, such as `Setting.Text` and `Setting.DrawImage`.

* Added `Setting.IfStatement`: Easily dynamically edit your settings menu by showing different settings based on given conditions. 

* Added new parameters to `SplitColumn` and `SplitColumns` that greatly ease aligning settings between columns.

* Added paddings parameters to all settings: All settings can now be easily individually padded and moved around. [Read more here](https://github.com/15adhami/XmlExtensions/wiki/Parameters-Common-Among-All-Settings).

* `OptionalPatch` can now take as input a list of keys, so you can more easily perform operations that depend on multiple settings.

* Added `<decimals>` parameter to `Setting.Numeric`. You can now choose whether to use integers or floats. Important: If you previously used this setting to input floats, you must go back and edit your menu to add this node. It defaults to 0, meaning it will only accept integers by default.

With all these new additions, older settings such as `Setting.Group` also have much more use now.