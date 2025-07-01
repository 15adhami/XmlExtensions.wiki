```xml
<Operation Class="XmlExtensions.Action.RestartGame"/>
```
# Description
`XmlExtensions.Action.RestartGame` is an Action that restarts the game.

# Example
Adding a button which restarts the game when pressed:
```xml
<li Class="XmlExtensions.Setting.ApplyActions">
    <label>Restart Game</label>
    <actions>
        <li Class="XmlExtensions.Action.RestartGame"/>
    </actions>
</li>
```