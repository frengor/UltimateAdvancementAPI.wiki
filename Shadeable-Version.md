UltimateAdvancementAPI comes with a shadeable version. The shadeable version is a special version of the API that can be included in your project jar (usually this is done using a build tool like maven). Thus, you can package it alongside your project classes in a single jar and not install it as a separate plugin. However, this is not always the best solution.  
**You may use the shadeable version when**:  
* _You don't need the commands present in the plugin version._ Commands are not bundled in the shadeable version.
* _Other plugins don't need to use UltimateAdvancementAPI as well._ It is preferable to use the plugin version if multiple plugins will need the API. It is useless to have the same code repeated over and over.
* _Dependencies of your plugin won't need to use the shaded API._ Since the API will be shaded, the packages will become unclear due to relocation and someone could use the not-relocated ones instead. So it is prefereable to use the plugin version in this cases for cleareness.

***

# How to shade UltimateAdvancementAPI using Maven

To shade UltimateAdvancementAPI you need Maven or Gradle. This guide will use Maven, but the same can be done using Gradle.

Firstly, you need to add the following artifact as dependency instead of the standard `ultimateadvancementapi`. Remember to add the official maven repository.

> [!WARNING]  
> If you have **JitPack** declared in your repositories, make sure to declare the UltimateAdvancementAPI Maven repository *before* it! JitPack provides an empty jar instead of the correct one and this has already caused many issues in the past.

```xml
<repositories>
    <repository>
        <id>fren_gor</id>
        <url>https://nexus.frengor.com/repository/public/</url>
    </repository>
</repositories>
```
```xml
<dependency>
    <groupId>com.frengor</groupId>
    <artifactId>ultimateadvancementapi-shadeable</artifactId>
    <version>2.8.1</version>
    <scope>compile</scope>
</dependency>
```

> [!IMPORTANT]  
> *Starting from Minecraft 26.1, every server platform is Mojang mapped, so there is no difference between the normal UltimateAdvancementAPI artifact and the Mojang mapped one. Continue to read only if you're targeting an earlier Minecraft version.*
>
> If you're using a Mojang mapped server (like Paper 1.20.6-1.21.11), you'll need to shade the Mojang mapped version of UltimateAdvancementAPI instead, which can be done by adding the `mojang-mapped-legacy` classifier:
> ```xml
> <dependency>
>     <groupId>com.frengor</groupId>
>     <artifactId>ultimateadvancementapi-shadeable</artifactId>
>     <version>2.8.1</version>
>     <classifier>mojang-mapped-legacy</classifier>
>     <scope>compile</scope>
> </dependency>
> ```

<br>

### Relocating UltimateAdvancementAPI

Then, you need to use the maven-shade-plugin to relocate the `com.fren_gor.ultimateAdvancementAPI` package to something like `*yourPackage*.libs.com.fren_gor.ultimateAdvancementAPI`. This avoids having duplicate classes in different jars.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <configuration>
        <createDependencyReducedPom>false</createDependencyReducedPom>
        <minimizeJar>false</minimizeJar>
        <relocations>
            <relocation>
                <pattern>com.fren_gor.ultimateAdvancementAPI</pattern>
                <shadedPattern>*your package*.libs.com.fren_gor.ultimateAdvancementAPI</shadedPattern>
            </relocation>
        </relocations>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
> [!NOTE]  
> This automatically adds to your jar the folder `META-INF/.libs` with the licenses of UltimateAdvancementAPI's dependencies, so you don't need to worry about them.
>
> Also, remember to include the files `LICENSE`, `LGPL`, and `NOTICE` from UltimateAdvancementAPI in your final jar to follow the [LGPL license terms](https://www.gnu.org/licenses/lgpl-3.0.html). UltimateAdvancementAPI is licensed under LGPL. This means that you can use whatever license you want for your project, but you must include a copy of the LGPL, GPL, and NOTICE files in your final jar.  
> A tip is to add those files into the `META-INF` directory, so they don't get mixed with the real license of your project.

<br>

### Loading, enabling and disabling UltimateAdvancementAPI
Finally, you have to call the `load()`, `enable()` and `disable()` methods.
```java
public class MainClass extends JavaPlugin {

    private AdvancementMain main;
    private UltimateAdvancementAPI api;

    @Override
    public void onLoad() {
        main = new AdvancementMain(this);
        main.load();

        // Rest of your code
    }

    @Override
    public void onEnable() {
        // Enable UltimateAdvancementAPI using a file based database (SQLite)
        // You can use other databases classes — like MySQL, InMemory or a custom one — instead of the next line
        // DBs with built-in support can be found in the com.fren_gor.ultimateAdvancementAPI.database.impl package
        main.enable(() -> new SQLite(main, new File(getDataFolder(), "database.db")));

        // After the initialisation of AdvancementMain you can get an instance of the UltimateAdvancementAPI class
        api = UltimateAdvancementAPI.getInstance(this);

        // Rest of your code
    }

    @Override
    public void onDisable() {
        main.disable();

        // Rest of your code
    }

}
```