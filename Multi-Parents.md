## Multiparent
`Multiparent` are advancements that have multiple parents, i.e. when they have multiple advancements that converge into one `Advancement`. [`FakeAdvancements`](https://github.com/frengor/UltimateAdvancementAPI/wiki/FakeAdvancements) are used to show missing lines. The root cannot be one of the parents. Parents must be registered in the tab.

The usage of the `MultiParent` is very similar to `BaseAdvancement`. You have just other method to use with them, like:
* `#isEveryParentGranted(Player p)`
* `#isAnyParentGranted(Player p)`

[[/images/multiparent.png|png]]

Code example:
```java
	private AdvancementTab advancementTab;
    private RootAdvancement root;

    @Override
    public void onEnable() {

        advancementTab = UltimateAdvancementAPI.getInstance(this).createAdvancementTab("atab");

        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS_BLOCK, "Root         §c", AdvancementFrameType.TASK, false, false, 0, 1, "Your adventure start here");

        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

        AdvancementDisplay ad = new AdvancementDisplay(Material.ACACIA_LOG, "MultiParent!", AdvancementFrameType.TASK, true, true, 2, 1);

        AdvancementDisplay base = new AdvancementDisplay(Material.LAVA_BUCKET, "Advancement", AdvancementFrameType.TASK, true, true, 1, 0);
        AdvancementDisplay base2 = new AdvancementDisplay(Material.WATER_BUCKET, "Advancement", AdvancementFrameType.TASK, true, true, 1, 2);

        Adv adv1 = new Adv( "adv1", base, root);
        Adv adv2 = new Adv("adv2", base2, root);

		//create a new MultiParent and pass to it the parents
        MultiparentExample multiParentsAdvancement = new MultiparentExample( "multipare", ad, adv1, adv2);

        advancementTab.registerAdvancements(root, adv1 , adv2,multiParentsAdvancement);
        advancementTab.automaticallyShowToPlayers().automaticallyGrantRootAdvancement();

    }
```
```java
public class Adv extends BaseAdvancement {
    public Adv( @NotNull String key, @NotNull AdvancementDisplay display, @NotNull Advancement parent) {
        super( key, display, parent);
    }
    //...
}
```
```java
public class MultiparentExample extends MultiParentsAdvancement {
    public MultiparentExample(@NotNull String key, @NotNull AdvancementDisplay display, @NotNull BaseAdvancement... parents) {
        super(key, display, parents);
    }

    //...
}
```