The `AdvancementDisplay` class stores information about the advancement graphic aspects. It stores:

|Value             | Description
|:----------------:|:---:|
|Icon              | The itemstack that will be shown on the advancement GUI
|Title             | The title of the advancement, shown when a player hovers the advancement in the advancement GUI
|Description       | The description of the advancement, shown when a player hovers the advancement in the advancement GUI
|Frame Type        | The shape of advancement in the advancement GUI
|x                 | The x coordinate of the advancement in the advancement GUI
|y                 | The y coordinate of the advancement in the advancement GUI
|Show Toast        | Whether to show the [toast](./AdvancementDisplay#toast) when a player grants the advancement
|Announce Chat     | Whether to show the [announce message](./AdvancementDisplay#announcechat) on the chat when a player grants the advancement

Let's see them in detail.

***

## Advancement Coordinates
Advancements are displayed inside the advancement GUI based on two coordinates: `x` and `y`.  
The advancement GUI can be thought as a positive Cartesian Plane (so `x > 0` and `y > 0`), where the origin is fixed in the upper-left corner of the advancement GUI.  

![Advancement GUI Coordinate System](https://i.ibb.co/C1xJq3t/con-sfondo.png)

***

## Frame Types

### Task
[[/images/task.png|png]]

### Goal
[[/images/goal.png|png]]

### Challange
[[/images/challenge.png|png]]

## Toast
The toast is the notification that comes out at the top right when you complete an advancement.  
An example:  
[[/images/toast.png|png]]

Through the API it is also possible to send custom toast. Use the method UltimateAdvancementAPI#displayCustomToast()

***

## AnnounceChat
This message is sent to all online players on the server when someone completes an advancement.
There is a default message which is similar to the vanilla one:
[[/images/announce.png|png]]

If you go over the name of the advancement, the title and description of the advancement will be displayed:
[[/images/hover.png|png]]


To customize the hover message  override Advancement#getAnnounceMessage() method and return a BaseComponent[]