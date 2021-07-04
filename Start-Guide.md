create a root:

```java
private AdvancementTab advancementTab;
    private RootAdvancement root;

    @Override
    public void onEnable() {

        Bukkit.getPluginManager().registerEvents(this, this);

        //if you want to the enable SqlLite
        main.enableSQLite(new Fil`e(AdvancementPlugin.getInstance().getDataFolder(), "sqlLiteDbName"));


        advancementTab = UltimateAdvancementAPI.getInstance(this).createAdvancementTab("A_tab");

        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS, "Example root", AdvancementFrameType.TASK, false, false, 0, 0, "prova");

        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

        advancementTab.registerAdvancements(root);

    }

    @EventHandler
    public void onJoin(PlayerJoinEvent e) {

        Player p = e.getPlayer();
        advancementTab.showTab(p);

        root.grant(p);

    }
```