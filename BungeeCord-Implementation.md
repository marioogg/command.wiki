# BungeeCord

## Registering Commands
```java
public class MyPlugin extends Plugin {
    @Override
    public void onEnable() {
        // Recommended — scans the entire package
        BungeeCommandHandler.registerCommands("me.myplugin.commands", this);
        // Register a single class
        BungeeCommandHandler.registerCommands(MyCommands.class, this);
        // Register multiple classes at once
        BungeeCommandHandler.registerCommands(this, MyCommands.class, AdminCommands.class);
    }
}
```

## Differences from Bukkit

| | Bukkit | BungeeCord |
|---|---|---|
| Sender type | `org.bukkit.command.CommandSender` | `net.md_5.bungee.api.CommandSender` |
| Processor base class | `Processor<T>` | `BungeeProcessor<T>` |
| Handler | `BukkitCommandHandler` | `BungeeCommandHandler` |

## Error Messages
```java
BungeeCommandHandler.setNoPermissionMessage("You don't have permission.");
BungeeCommandHandler.setPlayerOnlyMessage("Only players can use this.");
BungeeCommandHandler.setConsoleOnlyMessage("Only console can use this.");
BungeeCommandHandler.setInternalErrorMessage("Internal error occurred.");
```

> Note: BungeeCord does not use `ChatColor` for coloring — use `§` codes or the `TextComponent` API directly.

## Further Reading
- [Parameters](Parameters)
- [Flags](Flags)
- [Subcommand Groups](Subcommand-Groups)
- [Custom Processors](Custom-Processors)
- [Help](Help)