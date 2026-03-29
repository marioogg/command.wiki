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
        <scope>compile</scope>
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
> **NOTE:** <br>
> It's recommended to relocate the library to avoid version conflicts with other plugins that use the framework.