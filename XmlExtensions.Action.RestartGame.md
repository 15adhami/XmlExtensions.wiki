```xml
<Operation Class="XmlExtensions.Action.RestartGame"/>
```
# Description
`XmlExtensions.Action.RestartGame` is an Action that restarts the game. It is recommended to add a confirmation to the button.

# Example
Adding a button which restarts the game when pressed:

![image](https://github.com/user-attachments/assets/51cbd418-807e-4fc8-bccb-43a6c8f0984a)

```xml
<li Class="XmlExtensions.Setting.SetColor">
    <color>(255,80,80)</color>
</li>
<li Class="XmlExtensions.Setting.Button">
    <label>Restart Game</label>
    <confirm>true</confirm>
    <message>Are you sure you want to restart the game?</message>
    <actions>
        <li Class="XmlExtensions.Action.RestartGame"/>
    </actions>
</li>
<li Class="XmlExtensions.Setting.SetColor"/>
```