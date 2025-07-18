```xml
<Operation Class="XmlExtensions.Action.RestartGame"/>
```
# Description
`XmlExtensions.Action.RestartGame` is an Action that restarts the game.

# Example
Adding a button which restarts the game when pressed:
```xml
<li Class="XmlExtensions.Setting.Button">
    <label>Restart Game</label>
    <confirm>true</confirm>
    <message>Are you sure you want to restart the game?</message>
    <actions>
        <li Class="XmlExtensions.Action.RestartGame"/>
    </actions>
</li>
```