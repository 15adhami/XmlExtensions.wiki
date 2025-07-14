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
![image](https://private-user-images.githubusercontent.com/35755361/465921454-eaa6fdfc-59c4-498b-a4eb-3ea06127831e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTI0ODMyMTEsIm5iZiI6MTc1MjQ4MjkxMSwicGF0aCI6Ii8zNTc1NTM2MS80NjU5MjE0NTQtZWFhNmZkZmMtNTljNC00OThiLWE0ZWItM2VhMDYxMjc4MzFlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MTQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzE0VDA4NDgzMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTczYjExMmQyYzJkNWEwMWQ4NjZhOGY3NmIxY2ZhM2RiZTViYjJiZTBjODkwNGUwM2I3MjU3M2UxYWRhNDNkZDImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.TAfC11Ui5V7oDr2WuTwkxIP7Rh7X45jazk7_F0MNe60)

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