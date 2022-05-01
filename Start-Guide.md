* [Adding UltimateAdvancementAPI to your project](./Start-Guide#adding-ultimateadvancementapi-to-your-project)
  * [Maven](./Start-Guide#maven)
  * [Gradle](./Start-Guide#gradle)
  * [Manually](./Start-Guide#manually)
  * [Shadeable Version](./Start-Guide#shadeable-version)
* [Getting an instance of the API](./Start-Guide#getting-an-instance-of-the-api)
* [Example Usage](./Start-Guide#example-usage)
* [Where to start](./Start-Guide#where-to-start)
***

### Adding UltimateAdvancementAPI to your project

The API is published on [maven](https://nexus.frengor.com/#browse/search=keyword%3Dultimateadvancementapi).  
**Javadoc** can be found at <https://frengor.com/javadocs/UltimateAdvancementAPI/latest/>.  
**Builds** can be found on Jenkins: <https://jenkins.frengor.com/job/UltimateAdvancementAPI/>.  

#### Maven

If you're using Maven, import UltimateAdvancementAPI adding these lines to your POM file.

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
    <artifactId>ultimateadvancementapi</artifactId>
    <version>2.1.2</version>
    <scope>provided</scope>
</dependency>
```

#### Gradle

If you're using Gradle, import UltimateAdvancementAPI adding these lines to your build script.

```gradle
repositories {
    maven { url 'https://nexus.frengor.com/repository/public/' }
}
```
```gradle
dependencies {
    compileOnly 'com.frengor:ultimateadvancementapi:2.1.2'
}
```
> Note: I don't use Gradle, if there are errors please open an issue or make a pull request.

#### Manually

Download the lastest API jar from the [downlaod page](https://frengor.com/UltimateAdvancementAPI/) or [Jenkins](https://jenkins.frengor.com/job/UltimateAdvancementAPI/) and add it to the build path of your project.

#### Shadeable Version

Shadeable version installation process can be found at [this page](./Shadeable-Version).

***

### Getting an instance of the API

To get an instance of the API use the `UltimateAdvancementAPI#getInstance(Plugin plugin)` method:

```java
UltimateAdvancementAPI api = UltimateAdvancementAPI.getInstance(yourPluginInstance);
```

If UltimateAdvancementAPI is not enabled it will throw a [APINotInstantiatedException](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/exceptions/APINotInstantiatedException.html).  

> Remember to add `depend: [UltimateAdvancementAPI]` or `softdepend: [UltimateAdvancementAPI]` to your **plugin.yml**.

***

### Example Usage

Simple example with the creation of an advancement tab with only one advancement.

```java
public class MainClass extends JavaPlugin implements Listener {

    private AdvancementTab advancementTab;
    private RootAdvancement root;
    private UltimateAdvancementAPI api;

    @Override
    public void onEnable() {
        api = UltimateAdvancementAPI.getInstance(this);

        advancementTab = api.createAdvancementTab("your_tab_name");

        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS_BLOCK, "Example root", AdvancementFrameType.TASK, true, true, 0, 0, "description");

        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

        advancementTab.registerAdvancements(root);

        Bukkit.getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onJoin(PlayerLoadingCompletedEvent e) {
        // Called after a player has successfully been loaded by the API
        Player p = e.getPlayer();
        // Here you can show tabs to players
        advancementTab.showTab(p);
    }
}
```

**Result:**  
![result](https://i.imgur.com/OuWHeUS.png)

### Where to start

To continue learning about the API we recommend that you read [AdvancementTab](https://github.com/frengor/UltimateAdvancementAPI/wiki/AdvancementTab) and [Advancement](https://github.com/frengor/UltimateAdvancementAPI/wiki/Advancements) pages.

If you're ready to get started, read our guide on how to use [UltimateAdvancementGenerator](https://github.com/frengor/UltimateAdvancementAPI/wiki/UltimateAdvancementGenerator)! It will make the creation of advancements more immediate.