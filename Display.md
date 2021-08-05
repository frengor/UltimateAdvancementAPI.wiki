The display groups all the graphic components into one object.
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

How to work with the Cartesian advancement plan:
A Cartesian plane with both positive axes and the y axis pointing down is used to accommodate the advancements. If there are few advancements, they are centered.

![plan](https://i.ibb.co/C1xJq3t/con-sfondo.png)

Frame Types

Task:
[[/images/task.png|png]]

Goal:
[[/images/goal.png|png]]

Challange:
[[/images/challenge.png|png]]

Toast:
il toast è quella notifica che esce in alto a destra quando completi un advancement.
Un esempio è:
[[/images/toast.png|png]]

attraverso l'api è possibile anche mandare toast custom.
UltimateAdvancementAPI#displayCustomToast()

AnnounceChat:
Questo messaggio viene mandato a tutti i player online nel server quando qualcuno completa un advancement.
Esiste un messaggio di default che è simile a quello vanilla:
[[/images/announce.png|png]]

se si va sopra il nome dell' advancement verra visualizzato come hover il titolo e la descrizione dello stesso
[[/images/hover.png|png]]


per metterne uno custom sovrascrivere il metodo Advancement#getAnnounceMessage() e ritornare un BaseComponent[]