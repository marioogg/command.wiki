### Note:
This implementation is valid for Bukkit and all of its variants (Spigot, Paper, custom forks... even Folia!)

### Registering Commands
```java
public class MainClass extends JavaPlugin {
    @Override
    public void onEnable() {
        // Recommended — scans the entire package and registers every @Command method found
        BukkitCommandHandler.registerCommands("me.marioogg.plugin.commands", this);
        // Register a single class
        BukkitCommandHandler.registerCommands(MyCommands.class, this);
        // Register multiple classes at once
        BukkitCommandHandler.registerCommands(this, MyCommands.class, AdminCommands.class);
    }
}
```
### @Command Annotation Reference
| Property        | Type       | Default | Description                                                                                    |
|-----------------|------------|---------|------------------------------------------------------------------------------------------------|
| `names`         | `String[]` | —       | One or more aliases. Supports sub-commands via spaces, e.g. `"f create"`.                      |
| `permission`    | `String`   | `""`    | Required permission node. Leave empty to allow everyone.                                       |
| `description`   | `String`   | `""`    | Short description shown in help messages.                                                      |
| `playerOnly`    | `boolean`  | `false` | Restricts the command to players only.                                                         |
| `consoleOnly`   | `boolean`  | `false` | Restricts the command to console only.                                                         |
| `async`         | `boolean`  | `false` | Runs the command off the main thread. On Folia, routes through `AsyncScheduler` automatically. |
| `allowComplete` | `boolean`  | `true`  | Whether tab completion is enabled for this command.                                            |
### @Param Annotation Reference
| Property       | Type      | Default | Description                                                                                                |
|----------------|-----------|---------|------------------------------------------------------------------------------------------------------------|
| `name`         | `String`  | —       | Display name used in the auto-generated usage message.                                                     |
| `required`     | `boolean` | `true`  | Whether the argument is mandatory. Optional arguments appear as `[name]` in the usage.                     |
| `concated`     | `boolean` | `false` | Joins all remaining arguments into a single `String`. Shown as `<name..>` in the usage.                    |
| `defaultValue` | `String`  | `""`    | Raw value passed through the processor when the argument is omitted. Only applies when `required = false`. |
### Command Examples
```java
public class MyCommands {
    // Basic command — teleports the sender to another player.
    // playerOnly = true restricts it to players. Player-not-found, usage and
    // permission messages are all generated automatically.
    // Usage: /teleport <player>
    @Command(names = {"teleport", "tp"}, permission = "myplugin.teleport", playerOnly = true)
    public void teleportCommand(Player sender, @Param(name = "target") Player target) {
        sender.teleport(target);
        sender.sendMessage(ChatColor.GREEN + "Teleported to " + target.getName() + ".");
    }
    // Multiple aliases — /message, /msg and /tell all map to this method.
    // concated = true joins every word after <player> into one string.
    // Usage: /msg <player> <message..>
    @Command(names = {"message", "msg", "tell"}, playerOnly = true)
    public void messageCommand(Player sender,
                               @Param(name = "player") Player target,
                               @Param(name = "message", concated = true) String message) {
        target.sendMessage(ChatColor.GRAY + "[" + sender.getName() + " -> you] " + message);
        sender.sendMessage(ChatColor.GRAY + "[you -> " + target.getName() + "] " + message);
    }
    // Optional argument — if <target> is omitted, the sender heals themselves.
    // defaultValue is parsed through the normal processor chain.
    // Usage: /heal [target]
    @Command(names = {"heal"}, permission = "myplugin.heal")
    public void healCommand(CommandSender sender,
                            @Param(name = "target", required = false) Player target) {
        Player toHeal = target != null ? target : (Player) sender;
        toHeal.setHealth(toHeal.getMaxHealth());
        sender.sendMessage(ChatColor.GREEN + "Healed " + toHeal.getName() + ".");
    }
    // consoleOnly — only the console may run this command.
    // Usage: /reload
    @Command(names = {"reload"}, permission = "myplugin.reload", consoleOnly = true)
    public void reloadCommand(CommandSender sender) {
        sender.sendMessage("Reloading configuration...");
    }
    // async = true — runs the method off the main thread, safe for blocking I/O.
    // On Folia this is automatically routed through AsyncScheduler.
    // Usage: /lookup <player>
    @Command(names = {"lookup"}, permission = "myplugin.lookup", async = true)
    public void lookupCommand(CommandSender sender, @Param(name = "player") OfflinePlayer target) {
        sender.sendMessage("UUID: " + target.getUniqueId());
    }
    // Sub-commands — "f create" and "faction create" are two aliases for the same method.
    // Usage: /f create <name>  |  /faction create <name>
    @Command(names = {"f create", "faction create"}, permission = "myplugin.faction.create", playerOnly = true)
    public void factionCreateCommand(Player sender, @Param(name = "name") String name) {
        sender.sendMessage(ChatColor.YELLOW + "Faction '" + name + "' created.");
    }
    // Sub-commands via @Subcommand — define root aliases once on the class.
    // See: https://github.com/marioogg/command/wiki/Subcommand-Groups
}
```
### @Subcommand Groups
`@Subcommand` on a class declares the root aliases once; every `@Command` method inside inherits them automatically. Changing the root name updates all subcommands at once. See the dedicated **[Subcommand Groups](https://github.com/marioogg/command/wiki/Subcommand-Groups)** page for full details and examples.

```java
@Subcommand(names = {"faction", "f"})
public class FactionCommands {
    // Registered as: /faction create, /f create
    @Command(names = {"create"}, permission = "myplugin.faction.create", playerOnly = true)
    public void create(Player sender, @Param(name = "name") String name) {
        sender.sendMessage(ChatColor.YELLOW + "Faction '" + name + "' created.");
    }
    // Registered as: /faction disband, /f disband
    @Command(names = {"disband"}, permission = "myplugin.faction.disband", playerOnly = true)
    public void disband(Player sender) {
        sender.sendMessage(ChatColor.RED + "Your faction has been disbanded.");
    }
    // Shown when /faction or /f is run with no recognizable subcommand.
    @Help(names = {"faction", "f"})
    public void help(CommandSender sender) {
        sender.sendMessage(ChatColor.YELLOW + "/f create <name> — Create a faction.");
        sender.sendMessage(ChatColor.YELLOW + "/f disband — Disband your faction.");
    }
}
```
### @Help Example
`@Help` catches commands whose name starts with one of the given prefixes whenever no better-matching `@Command` is found. When using `@Subcommand` groups, place `@Help` in the same class and list the root aliases as its names — see the [Subcommand Groups](https://github.com/marioogg/command/wiki/Subcommand-Groups) page for a combined example.

For standalone (non-grouped) commands:
```java
public class FactionCommands {
    @Command(names = {"f create", "faction create"}, permission = "myplugin.faction.create", playerOnly = true)
    public void factionCreateCommand(Player sender, @Param(name = "name") String name) {
        sender.sendMessage(ChatColor.YELLOW + "Faction '" + name + "' created.");
    }
    @Command(names = {"f disband", "faction disband"}, permission = "myplugin.faction.disband", playerOnly = true)
    public void factionDisbandCommand(Player sender) {
        sender.sendMessage(ChatColor.RED + "Your faction has been disbanded.");
    }
    // Shown when /f or /faction is run with no recognizable sub-command.
    // If no @Help is registered, an auto-generated usage message is shown instead.
    @Help(names = {"f", "faction"})
    public void factionHelp(CommandSender sender) {
        sender.sendMessage(ChatColor.YELLOW + "/f create <name> — Create a faction.");
        sender.sendMessage(ChatColor.YELLOW + "/f disband — Disband your faction.");
    }
}
```
### Custom Processor Example
A `Processor<T>` teaches the framework how to convert a raw `String` argument into any type `T`, and optionally how to tab-complete it. Instantiating the processor registers it automatically — do this before registering commands.
```java
public class MainClass extends JavaPlugin {
    @Override
    public void onEnable() {
        new RankProcessor();
        // Or scan an entire package for processors:
        BukkitCommandHandler.registerProcessors("me.marioogg.plugin.processors", this);
        BukkitCommandHandler.registerCommands("me.marioogg.plugin.commands", this);
    }
}
public enum Rank { MEMBER, MODERATOR, ADMIN }
public class RankProcessor extends Processor<Rank> {
    // Return null to abort execution; the sender has already been notified.
    @Override
    public Rank process(CommandSender sender, String supplied) {
        try {
            return Rank.valueOf(supplied.toUpperCase());
        } catch (IllegalArgumentException e) {
            sender.sendMessage(ChatColor.RED + "Unknown rank '" + supplied + "'. Valid: MEMBER, MODERATOR, ADMIN.");
            return null;
        }
    }
    @Override
    public List<String> tabComplete(CommandSender sender, String supplied) {
        return Arrays.stream(Rank.values())
                .map(r -> r.name().toLowerCase())
                .filter(name -> name.startsWith(supplied.toLowerCase()))
                .collect(Collectors.toList());
    }
}
// Rank can now be used as a parameter type anywhere:
public class AdminCommands {
    @Command(names = {"setrank"}, permission = "myplugin.setrank")
    public void setRankCommand(CommandSender sender,
                               @Param(name = "player") Player target,
                               @Param(name = "rank") Rank rank) {
        sender.sendMessage(ChatColor.GREEN + "Set " + target.getName() + "'s rank to " + rank.name() + ".");
    }
}
```