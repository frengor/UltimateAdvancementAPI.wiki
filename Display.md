The display groups all the graphic components into one object
The display consists of:

|Name              |           Description                                                              |       Values                                      |  
|:---:|:---:|:---:|                                                                                                                                         
|icon              |      the itemstack that will be shown                                              | ItemStack/Material                                |     
|title             |      the title of the advancement                                                  |   string                                          | 
|frame             |        the shape of advancement                                                    |  TASK (sqare), GOAL(rounded), CHALLENGE(spikes)   |   
|showToast         |       when the advancement is done show the toast message                          |    boolean                                        |   
|announceChat      |     when the advancement is done show the text message in chat to online players   |     boolean                                       |      
|x                 |         x coordinate                                                               |       positive int                                |           
|y                 |          y coordinate                                                              |         positive int                              |       
|description       |        all text lines that describes the advancement                               |       list of string                              |  

Constructors:<br/>
`AdvancementDisplay(ItemStack icon,  String title,  AdvancementFrameType frame, boolean showToast, boolean announceChat, float x, float y,  List<String> description)`<br/>
`AdvancementDisplay(Material icon,  String title,  AdvancementFrameType frame, boolean showToast, boolean announceChat, float x, float y,  String... description)`<br/>
`AdvancementDisplay(Material icon,  String title,  AdvancementFrameType frame, boolean showToast, boolean announceChat, float x, float y,  List<String> description) `<br/>
`AdvancementDisplay(ItemStack icon,  String title,  AdvancementFrameType frame, boolean showToast, boolean announceChat, float x, float y,  String... description) `<br/>


How to work with the Cartesian advancement plan:
A Cartesian plane with both positive axes and the y axis pointing down is used to accommodate the advancements. If there are few advancements, they are centered.

![plan](https://i.ibb.co/C1xJq3t/con-sfondo.png)