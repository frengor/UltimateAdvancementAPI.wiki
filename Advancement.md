## Advancement
Advancement is an abstract class, it can't be extended but is it is important to undestand how this API works

his costructor is:
`Advancement( AdvancementTab advancementTab,  String key,  AdvancementDisplay display, @Range(from = 1, to = Integer.MAX_VALUE) int maxCriteria)`

|Name                 |                      Description                           |         Values              |            
|      :---:               |                                   :---:                         |          :---:                   | 
|advancementTab       |  instance of tab that advancement belong to                 |        object instance      |     
|key                  |         unique id to recognize the advancement             |          string             |    
|display              |    instance of display describing how it might be shown    |            object instance  |  
|maxCriteria          |        how many steps the progression is divided into      |                int          |



### Usefull Methods:

`int getTeamCriteria( UUID uuid)`<br/>
given a uuid it returns the progression of the advancement of the player/team


`boolean isGranted( UUID uuid)`<br/>
returns if the advancement has been completed

`int incrementTeamCriteria( Player player, int increment, boolean giveReward)`<br/>
use this method to increment the progression of a team<br/>
you can omit:<br/>
increment - 1 as defalut<br/>
giveReward - true ad defalut<br/>

`void setCriteriaTeamProgression( Player player, @Range(from = 0, to = Integer.MAX_VALUE) int criteria, boolean giveReward)`<br/>
use this method to set the progression of a team<br/>
you can omit:<br/>
giveReward - true as defalut<br/>


...


rootadvancement:

the rootadvancement is the main advancement, where all the others gradually connect. it is present only once for each tab

parameters:

|name               |                        description                            |        values                         |                       
|:---:|:---:                                                                                  |   :---:                                    |                    
|advancementTab     |    istance of tab that advancement belong to                  |       object instance                 |             
|key                |           unique id to recognize the advancement              |         string                        |       
|display            |      instance of display describing how it might be shown     |           object instance             |     
|backgroundTexture  |        texture path that will be used as background of the tab| string eg: "textures/block/stone.png" |     
|maxCriteria        |          how many steps the progression is divided into       |               int                     |
 
`RootAdvancement( AdvancementTab advancementTab,  String key,  AdvancementDisplay display,  String backgroundTexture, int maxCriteria)`