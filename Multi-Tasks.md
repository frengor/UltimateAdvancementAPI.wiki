## TaskAdvancement
`TaskAdvancements` are `Advancement` that are saved on the database but cannot be shown to the players in the tabs. They are used to keep track of tasks or quests and these do not want to be shown to players; but useful in code development. They require an instance of the multitask as a parameter.

***

## MultiTask
The completion of this `Advancement` requires the completion of some tasks (`TaskAdvancements`). The shown maxCriteria is the sum of the maxCriteria of the tasks and the shown progression is the sum of the task progressions. 
The tasks must not be registered in the `AdvancementTab` but in the `MultiTasksAdvancement`.

Practical examples of use cases:
* Create a single fishing Advancement, but requiring more types of fish. Create a task for each type of fish and keep track of progress.
* Create a single advancement for a crafting series. For example, craft a complete set of iron armor. Each piece of armor is a task.

[[/images/multitask.gif|png]]

Code example:
```java
	private AdvancementTab advancementTab;
    private RootAdvancement root;

    @Override
    public void onEnable() {
	
        advancementTab = UltimateAdvancementAPI.getInstance(this).createAdvancementTab("a_tab");

        AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS_BLOCK, "Root         §c", AdvancementFrameType.TASK, false, false, 0, 0, "Your adventure start here");

        root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");

        AdvancementDisplay ad = new AdvancementDisplay(Material.ACACIA_LOG, "Dig!", AdvancementFrameType.TASK, true, true, 1, 0, "-Break 2 of Dirt", "-Break 4 of stone");

		//Create a new MultiTasks
        MultiTasksExample multiTasksExample = new MultiTasksExample("eg", ad, root, 6);
      
		//create the Tasks
        DirtTask dirtTask = new DirtTask("dirt", multiTasksExample, 2);
        StoneTask stoneTask = new StoneTask("stone", multiTasksExample, 4);

		//Register the tasks in the MultiTasksAdvancement
        multiTasksExample.registerTasks(dirtTask, stoneTask);

        advancementTab.registerAdvancements(root, multiTasksExample);
		advancementTab.automaticallyShowToPlayers().automaticallyGrantRootAdvancement();
    }
```
```java
public class MultiTasksExample extends MultiTasksAdvancement {
    public MultiTasksExample(@NotNull String key, @NotNull AdvancementDisplay display, @NotNull Advancement parent, @Range(from = 1L, to = 2147483647L) int maxCriteria) {
        super(key, display, parent, maxCriteria);

    }

    @Override
    public void giveReward(@NotNull Player player) {
		//run this code when the advancement is granted
        player.sendMessage("You did it! You won nothing");
    }
}
```
```java
public class DirtTask extends TaskAdvancement {

    public DirtTask(@NotNull String key, @NotNull AbstractMultiTasksAdvancement multitask, @Range(from = 1L, to = 2147483647L) int maxCriteria) {
        super(key, multitask, maxCriteria);

        registerEvent(BlockBreakEvent.class, e -> {
            Player p = e.getPlayer();
			//check if the player has broken a block of Dirt and increment progression
            if (isVisible(p) && !isGranted(p) && e.getBlock().getType() == Material.DIRT) {
                incrementProgression(p);
            }
        });
		
		//You can add a in-middle reward by completing the task; just override the giveReward() method and add the rewards.
		
    }
}
```
```java
public class StoneTask extends TaskAdvancement {

    public StoneTask(@NotNull String key, @NotNull AbstractMultiTasksAdvancement multitask, @Range(from = 1L, to = 2147483647L) int maxCriteria) {
        super(key, multitask, maxCriteria);

        registerEvent(BlockBreakEvent.class, e -> {
            Player p = e.getPlayer();
			//check if the player has broken a block of Stone and increment progression
            if (isVisible(p) && !isGranted(p) && e.getBlock().getType() == Material.STONE) {
                incrementProgression(p);
            }
        });
		//You can add a in-middle reward by completing the task; just override the giveReward() method and add the rewards.

    }
}
```