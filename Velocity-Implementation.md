## Velocity
Commands on Velocity use the same `@Command`, `@Help` and `@Param` annotations. The key differences are:
- The sender type is `com.velocitypowered.api.command.CommandSource`.
- The entry point is `VelocityCommandHandler`, which requires both the plugin instance and the `ProxyServer` since Velocity plugins do not extend a base class.
- Custom processors extend `VelocityProcessor<T>` instead of `Processor<T>`.
- Messages use the Adventure `Component` API instead of legacy `ChatColor` strings.
### Registering Commands
```java
@Plugin(id = "myplugin", name = "MyPlugin", version = "1.0")
public class MainClass {
    private final ProxyServer server;
    @Inject
    public MainClass(ProxyServer server) {
        this.server = server;
    }
    @Subscribe
    public void onProxyInitialize(ProxyInitializeEvent event) {
        // Recommended — scans the entire package
        VelocityCommandHandler.registerCommands("me.marioogg.plugin.commands", this, server);
        // Register a single class
        VelocityCommandHandler.registerCommands(MyCommands.class, this, server);
        // Register multiple classes at once
        VelocityCommandHandler.registerCommands(this, server, MyCommands.class, AdminCommands.class);
    }
}
```
### Command Examples
```java
public class MyCommands {
    // Basic command available to everyone.
    // Usage: /ping
    @Command(names = {"ping"})
    public void pingCommand(CommandSource source) {
        source.sendMessage(Component.text("Pong!", NamedTextColor.GREEN));
    }
    // Broadcasts a message to all players on the network.
    // Usage: /alert <message..>
    @Command(names = {"alert"}, permission = "myplugin.alert")
    public void alertCommand(CommandSource source,
                             @Param(name = "message", concated = true) String message) {
        VelocityCommandHandler.getProxy().getAllPlayers()
                .forEach(p -> p.sendMessage(Component.text("[Alert] " + message, NamedTextColor.RED)));
        source.sendMessage(Component.text("Alert sent.", NamedTextColor.GREEN));
    }
    // playerOnly restricts this to connected players.
    // Optional <server> argument — defaults to "hub" when omitted.
    // Usage: /hub [server]
    @Command(names = {"hub", "lobby"}, permission = "myplugin.hub", playerOnly = true)
    public void hubCommand(CommandSource source,
                           @Param(name = "server", required = false, defaultValue = "hub") String serverName) {
        Player player = (Player) source;
        VelocityCommandHandler.getProxy().getServer(serverName).ifPresentOrElse(
                server -> player.createConnectionRequest(server).fireAndForget(),
                () -> source.sendMessage(Component.text("Server '" + serverName + "' not found.", NamedTextColor.RED))
        );
    }
    // async = true — runs off the main thread via Velocity's scheduler.
    // Usage: /lookup <player>
    @Command(names = {"lookup"}, permission = "myplugin.lookup", async = true)
    public void lookupCommand(CommandSource source, @Param(name = "player") String playerName) {
        source.sendMessage(Component.text("Looking up " + playerName + "...", NamedTextColor.GRAY));
    }
    // Sub-commands via @Subcommand — define root aliases once on the class.
    // See: https://github.com/marioogg/command/wiki/Subcommand-Groups
}
```
### @Subcommand Groups
`@Subcommand` works identically on Velocity — place it on the class and every `@Command` method inherits the root aliases automatically. See the **[Subcommand Groups](https://github.com/marioogg/command/wiki/Subcommand-Groups)** page for full details.

```java
@Subcommand(names = {"proxy", "velocity"})
public class ProxyCommands {
    // Registered as: /proxy info, /velocity info
    @Command(names = {"info"}, permission = "myplugin.proxy.info")
    public void info(CommandSource source) {
        int count = VelocityCommandHandler.getProxy().getAllPlayers().size();
        source.sendMessage(Component.text("Online players: " + count, NamedTextColor.AQUA));
    }
    // Shown when /proxy or /velocity is run with no recognizable subcommand.
    @Help(names = {"proxy", "velocity"})
    public void help(CommandSource source) {
        source.sendMessage(Component.text("/proxy info — Show proxy information.", NamedTextColor.YELLOW));
    }
}
```
### Custom Processor Example
When a processor has constructor arguments, use `super(TheType.class)` so the framework can identify the type it handles without relying on generic type inference.
```java
@Plugin(id = "myplugin", name = "MyPlugin", version = "1.0")
public class MainClass {
    private final ProxyServer server;
    @Inject
    public MainClass(ProxyServer server) {
        this.server = server;
    }
    @Subscribe
    public void onProxyInitialize(ProxyInitializeEvent event) {
        new ConnectedPlayerProcessor(server);
        // Or scan an entire package:
        VelocityCommandHandler.registerProcessors("me.marioogg.plugin.processors", this);
        VelocityCommandHandler.registerCommands("me.marioogg.plugin.commands", this, server);
    }
}
public class ConnectedPlayerProcessor extends VelocityProcessor<Player> {
    private final ProxyServer server;
    public ConnectedPlayerProcessor(ProxyServer server) {
        super(Player.class);
        this.server = server;
    }
    @Override
    public Player process(CommandSource source, String supplied) {
        return server.getPlayer(supplied).orElseGet(() -> {
            source.sendMessage(Component.text("Player '" + supplied + "' is not online.", NamedTextColor.RED));
            return null;
        });
    }
    @Override
    public List<String> tabComplete(CommandSource source, String supplied) {
        return server.getAllPlayers().stream()
                .map(Player::getUsername)
                .filter(name -> name.toLowerCase().startsWith(supplied.toLowerCase()))
                .collect(Collectors.toList());
    }
}
// Player can now be used as a parameter type anywhere:
public class AdminCommands {
    // Optional reason with a default value.
    // Usage: /kick <player> [reason]
    @Command(names = {"kick"}, permission = "myplugin.kick")
    public void kickCommand(CommandSource source,
                            @Param(name = "player") Player target,
                            @Param(name = "reason", concated = true, required = false, defaultValue = "Kicked by an administrator.") String reason) {
        target.disconnect(Component.text(reason, NamedTextColor.RED));
        source.sendMessage(Component.text("Kicked " + target.getUsername() + ".", NamedTextColor.GREEN));
    }
}
```