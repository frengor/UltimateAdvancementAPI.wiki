* [AdvancementDisplay](./AdvancementDisplay#advancementdisplay)
  * [Advancement Coordinates](./AdvancementDisplay#advancement-coordinates)
  * [Frame Types](./AdvancementDisplay#frame-types)
  * [Toast Notification](./AdvancementDisplay#toast-notification)
  * [Announce Message](./AdvancementDisplay#announce-message)
* [AdvancementDisplay Builder](./AdvancementDisplay#advancementDisplay-builder)
* [AdvancementDisplay vs FancyAdvancementDisplay](./AdvancementDisplay#advancementdisplay-vs-fancyadvancementdisplay)
* [CoordAdapter](./AdvancementDisplay#CoordAdapter)
***

### AdvancementDisplay
The `AdvancementDisplay` class stores information about the advancement graphic aspects. It stores:

|Value             | Description
|:----------------:|:---:|
|Icon              | The itemstack that will be shown on the advancement GUI
|Title             | The title of the advancement, shown when a player hovers the advancement in the advancement GUI
|Description       | The description of the advancement, shown when a player hovers the advancement in the advancement GUI
|Frame Type        | The shape of advancement in the advancement GUI
|x                 | The [x coordinate](./AdvancementDisplay#advancement-coordinates) of the advancement in the advancement GUI
|y                 | The [y coordinate](./AdvancementDisplay#advancement-coordinates) of the advancement in the advancement GUI
|Show Toast        | Whether to show the [toast](./AdvancementDisplay#toast-notification) when a player grants the advancement
|Announce Chat     | Whether to show the [announce message](./AdvancementDisplay#announce-message) on the chat when a player grants the advancement

Let's see them in detail.

### Advancement Coordinates
Advancements are displayed inside the advancement GUI based on two coordinates: `x` and `y`.  
The advancement GUI can be thought as a positive Cartesian Plane (so `x >= 0` and `y >= 0`), where the origin is fixed in the upper-left corner of the advancement GUI.  

UltimateAdvancementAPI supports negative coordinates **since `2.1.0`** through the [CoordAdapter class](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/util/CoordAdapter.html).

![Advancement GUI Coordinate System](https://i.ibb.co/C1xJq3t/con-sfondo.png)

> Note that the y-axis is going downwards

### Frame Types

There are three possible frame types, enumerated in `AdvancementFrameType`:

| Frame Type | Result |
| :--------: | :----: |
| Task | ![Task](./images/task.png) |
| Goal | ![Goal](./images/goal.png) |
| Challange | ![Challange](./images/challenge.png) |

### Toast Notification
A toast is a notification that comes out at the top-right of the player screen when they complete an advancement:  

![A toast message.](./images/toast.png)

> Through the API it's also possible to send custom toast using [`UltimateAdvancementAPI#displayCustomToast(...)`](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#displayCustomToast(org.bukkit.entity.Player,com.fren_gor.ultimateAdvancementAPI.advancement.display.AdvancementDisplay)).

### Announce Message
The announce message is sent to all online players on the server when someone completes an advancement. It is handled in the `Advancement` class by the method [`Advancement#getAnnounceMessage(Player player)`](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#getAnnounceMessage(org.bukkit.entity.Player)).
It prints a message which is like the vanilla one:

![Message](./images/announce.png)

When it gets hovered the title and description of the advancement will be displayed:

![Message Hover](./images/hover.png)

> `Advancement#getAnnounceMessage(Player player)` uses [`AdvancementDisplay#getChatTitle()`](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementDisplay.html#getChatTitle()) and [`AdvancementDisplay#getChatDescription()`](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementDisplay.html#getChatDescription()) to get the title and description to be displayed.

## AdvancementDisplay Builder

You can also create a new `AdvancementDisplay` from its `Builder`. Here are some examples:

```java
AdvancementDisplay d1 = new AdvancementDisplay.Builder(Material.SPRUCE_WOOD, "Display 1").challengeFrame().announceChat().showToast().coords(0, 2).description("line1", "line2").build();

AdvancementDisplay d2 = new AdvancementDisplay.Builder(Material.DIAMOND_AXE, "Display 2").taskFrame().announceChat().x(10).build();
```

| Feature | Required | Default Value |
| :--------: | :----: | :----: |
| Icon | Yes | - |
| Title | Yes | - |
| Description | No | Empty list |
| AdvancementFrameType | No | `AdvancementFrameType.TASK` |
| ShowToast | No | `false` |
| AnnounceChat | No | `false` |
| x | No | `0` |
| y | No | `0` |

## AdvancementDisplay vs FancyAdvancementDisplay

In addition to `AdvancementDisplay`, UltimateAdvancementAPI contains also the `FancyAdvancementDisplay` class, which should provide a fancier advancement.  
The main differeces are:

| Feature | AdvancementDisplay | FancyAdvancementDisplay | Description |
| :-----: | :----------------: | :---------------------: | :---------: |
| Title default color | [Depends on the frame type](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementFrameType.html#getColor()) | White (`§f`) | In vanilla, the advancement title color is lime (`§a`) for tasks and goals, purple (`§5`) for challenges. `FancyAdvancementDisplay` sets it to white, while `AdvancementDisplay` follows vanilla. Default color doesn't obviously matter if the title line starts with a color code. |
| Description default color | [Depends on the frame type](https://frengor.com/javadocs/UltimateAdvancementAPI/2.0.0/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementFrameType.html#getColor()) | Light gray (`§7`) | In vanilla, the advancement description color is lime (`§a`) for tasks and goals, purple (`§5`) for challenges. `FancyAdvancementDisplay` sets it to light gray, while `AdvancementDisplay` follows vanilla. Default color doesn't obviously matter if every description line starts with a color code. |
| Empty line between title and description | No empty line is added | An empty line is added if there isn't one already | Title and description can be separated by an empty line. That is automatically added by `FancyAdvancementDisplay`, while `AdvancementDisplay` never adds it. |

## CoordAdapter

The CoordAdapter was added to support the negative coordinates.

Steps to add it in your code:
* Create the `AdvancementKey` for every advancement of the `AdvancementTab`.
* Create a new `CoordAdapter` for the tab via builder.
* When you create the advancements you have to pass them the coords calling the `CoordAdapter` of the tab.

Code example:

```java
tab0 = api.createAdvancementTab("tab0");

AdvancementKey oak_sapling0Key = new AdvancementKey(tab0.getNamespace(), "oak_sapling0");
AdvancementKey oak_sapling1Key = new AdvancementKey(tab0.getNamespace(), "oak_sapling1");

CoordAdapter adaptertab0 = CoordAdapter.builder().add(oak_sapling0Key, -1f, 0f).add(oak_sapling1Key, -2f, 0f).build();

RootAdvancement oak_sapling0 = new RootAdvancement(tab0, "oak_sapling0", new AdvancementDisplay(Material.OAK_SAPLING, "oak_sapling0", AdvancementFrameType.TASK, true, true, adaptertab0.getX(oak_sapling0Key), adaptertab0.getY(oak_sapling0Key)),"textures/block/red_terracotta.png",1);

Oak_sapling1 oak_sapling1 = new Oak_sapling1(oak_sapling0,adaptertab0.getX(oak_sapling1Key), adaptertab0.getY(oak_sapling1Key));

tab0.registerAdvancements(oak_sapling0 ,oak_sapling1 );
```
