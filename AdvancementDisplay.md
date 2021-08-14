## Components
The display groups all the graphic components into one object.
The display consists of:

|Name              |           Description                                                              |       Values                                      |  
|:---:|:---:|:---:|                                                                                                                                         
|icon              |      the itemstack that will be shown                                              | ItemStack/Material                                |     
|title             |      the title of the advancement                                                  |   string                                          | 
|frame             |        the shape of advancement                                                    |  TASK, GOAL, CHALLENGE   |   
|showToast         |       when the advancement is done show the toast message                          |    boolean                                        |   
|announceChat      |     when the advancement is done show the text message in chat to online players   |     boolean                                       |      
|x                 |         x coordinate                                                               |       positive int                                |           
|y                 |          y coordinate                                                              |         positive int                              |       
|description       |        all text lines that describes the advancement                               |       list of string                              |  

***

## How to work with the Advancement plan
Advancement plan work as a Cartesian plane with both positive axes. The y-axis point down. 
If there are few advancements, they are centered.

![plan](https://i.ibb.co/C1xJq3t/con-sfondo.png)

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