```xml
<li Class="XmlExtensions.Action.FloatMenu">
    <key></key>
    <defaultValue></defaultValue>
    <options>
        <li>
            <label></label>
            <value></value>
            <tKey>default = null</tKey>
        </li>
        <!-- List of options here -->
    </options>
</li>
```
# Description
`XmlExtensions.Action.FloatMenu` is an Action which opens a floating menu at the mouse location. The clicked option will then be used to reassign the given key.

# Parameters
* `string key`: This is the key you want to assign to the FloatMenu.

* `string defaultValue = null`: The default value of this setting.

* `list<Option> options` The list of options for the FloatMenu. Each option must include a `label` and a `defaultValue`. If a `tKey` is provided, it will be used to translate the label.

# Example
In this example we create a button which displays a floating menu on click:

![image](https://github.com/user-attachments/assets/eec24451-ffbc-47ac-a4d5-03c442a43c19)

The code:
```xml
<li Class="XmlExtensions.Setting.Button">
    <label>Floating Menu</label>
    <actions>
        <li Class="XmlExtensions.Action.FloatMenu">
            <key>floatKey1</key>
            <defaultValue>1</defaultValue>
            <options>
                <li>
                    <label>option 1</label>
                    <value>1</value>
                </li>
                <li>
                    <label>option 2</label>
                    <value>2</value>
                </li>
            </options>
        </li>
    </actions>
</li>
```


