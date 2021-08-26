```xml
<Operation Class="XmlExtensions.Setting.TabView">
    <tabs>
        <li>
            <label>Tab label here</label>
            <settings>
                <li Class="XmlExtensions.Setting.Something">
                </li>
                <!--As many settings in this tab as you want-->
            </settings>
        </li>
        <!--As many tabs as you want-->
    </tabs>
</Operation>
```
# Description
`XmlExtensions.Setting.TabView` is a patch operation that is meant to only be used in `XmlExtensions.CreateSettings`. It creates a bar of tabs, and displays settings under each of them depending on which tab is currently selected. Each tab has a label and a list of settings that will be associated with it.

The height of the tab bar is 45px.

# Parameters
* `List<Tab> tabs`: The list of tabs that will be displayed.

# Example
Here is a simple example of showing two tabs that display the current tab that is selected.\

```xml
<li Class="XmlExtensions.Setting.TabView">
    <tabs>
        <li>
            <label>Tab 1</label>
            <settings>
                <li Class="XmlExtensions.Setting.Text">
                    <text>Tab 1 is selected</text>
                </li>
            </settings>
        </li>
        <li>
            <label>Tab 2</label>
            <settings>
                <li Class="XmlExtensions.Setting.Text">
                    <text>Tab 2 is selected</text>
                </li>
            </settings>
        </li>
    </tabs>
</li>
```
