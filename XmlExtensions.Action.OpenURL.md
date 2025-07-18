```xml
<li Class="XmlExtensions.Action.OpenURL">
    <url></url>
</li>
```
# Description
`XmlExtensions.Action.OpenURL` is an action that opens the browser to a given webpage.

# Parameters
* `string url`: The URL of the webpage to navigate to.

# Example
An example use for this action is to use it along with `Setting.DrawImage` or `Setting.Text` to open your mod's GitHub or Wiki:
![image](https://github.com/user-attachments/assets/eaa6fdfc-59c4-498b-a4eb-3ea06127831e)

```xml
<li Class="XmlExtensions.Setting.SetColor">
    <color>(0, 102, 204)</color>
</li>
<li Class="XmlExtensions.Setting.Text">
    <text>Wiki Link</text>
    <anchor>Middle</anchor>
    <actions>
	<li Class="XmlExtensions.Action.OpenURL">
	    <url>https://github.com/15adhami/XmlExtensions</url>
        </li>
    </actions>
</li>
```