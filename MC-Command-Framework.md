### DISCLAIMER:
I did not make nor helped in the initial development of this project. All the credit goes to [ashtton](https://github.com/ashtton) and his [original project](https://github.com/ashtton/spigot-command-api).
What I'll actually do is maintain this plugin updated and according to my needs, while keeping it public, as far as providing builds on my Maven repository (check below).
To keep my Java packages ordered, I'll probably rename the packages to `me.marioogg.*` (already in process), although this message will stay here because my intention will never be skidding other ones code. If you have any kind of proposal to add a feature, open a [pull request](https://github.com/marioogg/command/pulls) or an [issue](https://github.com/marioogg/command/issues)

### Features
* Creates usage messages for you
* Automatically parses parameters
* Easily register all your commands
* No need for commands in plugin.yml / bungee.yml
* Makes it easier than ever to create commands
* Automatic tab completion
* Tab completion for your custom objects via processors
* Supports Bukkit, Spigot, Paper, Folia, BungeeCord and Velocity
> **NOTE:** <br>
> It's recommended to relocate the library to avoid version conflicts with other plugins that use the framework.
### Parsing
**Bukkit / Spigot / Paper / Folia:**
* **Numbers:** Integer, Long, Double, Float
* **Players:** Player, OfflinePlayer
* **Misc:** World, Boolean, Duration, ChatColor, GameMode
**BungeeCord:**
* **Numbers:** Integer, Long, Double, Float
* **Misc:** Boolean
**Velocity:**
* **Numbers:** Integer, Long, Double, Float
* **Misc:** Boolean
You can also register custom processors for any type — see the processor examples below.
---
### Maven & Gradle Implementation
![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmaven.marioogg.dev%2Fservice%2Frest%2Fv1%2Fsearch%3Frepository%3Dpublic%26group%3Dme.marioogg%26name%3Dcommand%26sort%3Dversion%26direction%3Ddesc&query=$.items[0].version&label=Nexus&color=0A66C2&style=for-the-badge)

**Maven:** In your *pom.xml*, add the repository and dependency.
> **Important:** Replace `VERSION` with the latest version shown in the badge above.
```xml
<repositories>
    <repository>
        <id>marioogg</id>
        <url>https://maven.marioogg.dev/repository/public/</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>me.marioogg</groupId>
        <artifactId>command</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```
**Gradle:** In your *build.gradle*, add the repository and dependency.
> **Important:** Replace `VERSION` with the latest version shown in the badge above.
```groovy
repositories {
    maven { url 'https://maven.marioogg.dev/repository/public/' }
}
dependencies {
    implementation 'me.marioogg.command:command:VERSION'
}
```