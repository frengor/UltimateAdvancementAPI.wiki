* [Adding UltimateAdvancementAPI to your project](./Start-Guide#adding-ultimateadvancementapi-to-your-project)
  * [Maven](./Start-Guide#maven)
  * [Gradle](./Start-Guide#gradle)
  * [Manually](./Start-Guide#manually)
  * [Shadeable Version](./Start-Guide#shadeable-version)
* [Getting an instance of the API](./Start-Guide#getting-an-instance-of-the-api)
* [Example Usage](./Start-Guide#example-usage)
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
		
		//get the UltimateAdvancementAPI plugin instance
        api = UltimateAdvancementAPI.getInstance(this);

		//make a new tab
        advancementTab = api.createAdvancementTab("your_tab_name");

		//make a new AdvancementDisplay for the root of the AdvancementTab
        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS_BLOCK, "Example root", AdvancementFrameType.TASK, true, true, 0, 0, "description");

		//make a new RootAdvancement
        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

		//register in the AdvancementTab all the advancements, in this case only the RootAdvancement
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

Other ways to register events are:
* If you want the tab will show to the players when join the server, just use the method inside `AdvancementTab#automaticallyShowToPlayers()`
* Use the `Event Manager` inside the `AdvancementTab`. The manager is disposed when the tab is hidden.
```java
tab.registerEvent(PlayerLoadingCompletedEvent.class, e -> {
/*  code for the event   */
});
```

Let's add a new `Advancement` linked to the root. It will be completed breaking 10 block of logs.
Create a new class that extends `BaseAdvancement`

```java
public class WoodBreaker extends BaseAdvancement {
    public WoodBreaker(Advancement parent) {
		//set up the information of the advancement
        super("woodbreaker", new AdvancementDisplay(Material.ACACIA_LOG, "Break 10 block of logs", AdvancementFrameType.TASK, true, true, 1f, 0f, "Reward: a Diamond Axe!"), parent, 10);
		
		//register the BlockBreakEvent via Event Manager
		registerEvent(BlockBreakEvent.class, (e) -> {
				Player p = e.getPlayer();
				Material m = e.getBlock().getType();

				//check if the advancement is visible to the player and if the broken block is a log
				if (isVisible(p) && (m == Material.ACACIA_LOG || m == Material.OAK_LOG)) {
					//increment the progression of the player by one, if the advancement was completed the event will trigger giveReward() method.
					incrementProgression(p);
				}

			});
        
    }

    @Override
    public void giveReward(@NotNull Player player) {
        super.giveReward(player);
		//give the reward to the player and send him a message
        player.getInventory().addItem(new ItemStack(Material.DIAMOND_AXE));
        player.sendMessage("§aYou won a Diamond Axe!");

    }
}
```

Now we can go back to the initial code and load the new advancement.

```java
public class MainClass extends JavaPlugin {

    private AdvancementTab advancementTab;
    private RootAdvancement root;
    private UltimateAdvancementAPI api;

    @Override
    public void onEnable() {
		
		//get the UltimateAdvancementAPI plugin instance
        api = UltimateAdvancementAPI.getInstance(this);

		//make a new tab
        advancementTab = api.createAdvancementTab("your_tab_name");

		//make a new AdvancementDisplay for the root of the AdvancementTab
        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS_BLOCK, "Example root", AdvancementFrameType.TASK, true, true, 0, 0, "description");

		//make a new RootAdvancement
        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

		//create the WoodBreaker advancement
		WoodBreaker adv = new WoodBreaker(root);

		//register in the AdvancementTab all the advancements
        advancementTab.registerAdvancements(root, adv);
		
		//the tab will be visible when the player is online
		advancementTab.automaticallyShowToPlayers();

    }
}
```
