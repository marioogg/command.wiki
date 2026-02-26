Commands on BungeeCord use the same `@Command`, `@Help` and `@Param` annotations. The key differences are:
- The sender type is `net.md_5.bungee.api.CommandSender`.
- The entry point is `BungeeCommandHandler` instead of `CommandHandler`.
- Custom processors extend `BungeeProcessor<T>` instead of `Processor<T>`.
### Registering Commands
```java
public class MainClass extends Plugin {
    @Override
    public void onEnable() {
        // Recommended — scans the entire package
        BungeeCommandHandler.registerCommands("me.marioogg.plugin.commands", this);
        // Register a single class
        BungeeCommandHandler.registerCommands(MyCommands.class, this);
        // Register multiple classes at once
        BungeeCommandHandler.registerCommands(this, MyCommands.class, AdminCommands.class);
    }
}
```
### Command Examples
```java
public class MyCommands {
    // Basic command available to everyone.
    // Usage: /ping
    @Command(names = {"ping"})
    public void pingCommand(CommandSender sender) {
        sender.sendMessage(new TextComponent(ChatColor.GREEN + "Pong!"));
    }
    // Broadcasts a message across the whole network.
    // Usage: /alert <message..>
    @Command(names = {"alert"}, permission = "myplugin.alert")
    public void alertCommand(CommandSender sender,
                             @Param(name = "message", concated = true) String message) {
        ProxyServer.getInstance().broadcast(new TextComponent(ChatColor.RED + "[Alert] " + ChatColor.WHITE + message));
    }
    // Sends a player to a backend server.
    // Usage: /send <player> <server>
    @Command(names = {"send"}, permission = "myplugin.send")
    public void sendCommand(CommandSender sender,
                            @Param(name = "player") String playerName,
                            @Param(name = "server") String serverName) {
        ProxiedPlayer target = ProxyServer.getInstance().getPlayer(playerName);
        if (target == null) {
            sender.sendMessage(new TextComponent(ChatColor.RED + "Player not found."));
            return;
        }
        ServerInfo server = ProxyServer.getInstance().getServerInfo(serverName);
        if (server == null) {
            sender.sendMessage(new TextComponent(ChatColor.RED + "Server not found."));
            return;
        }
        target.connect(server);
        sender.sendMessage(new TextComponent(ChatColor.GREEN + "Sent " + target.getName() + " to " + server.getName() + "."));
    }
    // async = true — runs off the BungeeCord main thread.
    // Usage: /lookup <player>
    @Command(names = {"lookup"}, permission = "myplugin.lookup", async = true)
    public void lookupCommand(CommandSender sender, @Param(name = "player") String playerName) {
        sender.sendMessage(new TextComponent("Looking up " + playerName + "..."));
    }
    // Sub-commands work exactly the same as on Bukkit.
    // Usage: /proxy info
    @Command(names = {"proxy info"}, permission = "myplugin.proxy.info")
    public void proxyInfoCommand(CommandSender sender) {
        sender.sendMessage(new TextComponent("Online players: " + ProxyServer.getInstance().getOnlineCount()));
    }
    @Help(names = {"proxy"})
    public void proxyHelp(CommandSender sender) {
        sender.sendMessage(new TextComponent(ChatColor.YELLOW + "/proxy info — Show proxy information."));
    }
}
```
### Custom Processor Example
```java
public class MainClass extends Plugin {
    @Override
    public void onEnable() {
        new ProxiedPlayerProcessor();
        // Or scan an entire package:
        BungeeCommandHandler.registerProcessors("me.marioogg.plugin.processors", this);
        BungeeCommandHandler.registerCommands("me.marioogg.plugin.commands", this);
    }
}
public class ProxiedPlayerProcessor extends BungeeProcessor<ProxiedPlayer> {
    @Override
    public ProxiedPlayer process(CommandSender sender, String supplied) {
        ProxiedPlayer target = ProxyServer.getInstance().getPlayer(supplied);
        if (target == null) {
            sender.sendMessage(new TextComponent(ChatColor.RED + "Player '" + supplied + "' is not online."));
            return null;
        }
        return target;
    }
    @Override
    public List<String> tabComplete(CommandSender sender, String supplied) {
        return ProxyServer.getInstance().getPlayers().stream()
                .map(ProxiedPlayer::getName)
                .filter(name -> name.toLowerCase().startsWith(supplied.toLowerCase()))
                .collect(Collectors.toList());
    }
}
// ProxiedPlayer can now be used as a parameter type anywhere:
public class AdminCommands {
    // Optional reason with a default value.
    // Usage: /kick <player> [reason]
    @Command(names = {"kick"}, permission = "myplugin.kick")
    public void kickCommand(CommandSender sender,
                            @Param(name = "player") ProxiedPlayer target,
                            @Param(name = "reason", concated = true, required = false, defaultValue = "Kicked by an administrator.") String reason) {
        target.disconnect(new TextComponent(reason));
        sender.sendMessage(new TextComponent(ChatColor.GREEN + "Kicked " + target.getName() + "."));
    }
}
```