Teams are one of the core features of UltimateAdvancementAPI. Teams are used everywhere, for example, advancement progressions are saved per-team.  
Until now teams were not mentioned in the wiki to keep things simple, but to achieve the full potential of the API they are needed.

### How teams work
By default, every player is in their own team, containing only they. When a new player joins, a new team is created and the player gets added to it.

Every player progression, as said before, is saved per-team. Thus, by default, every player has "their own advancement progression". If two players must have the same progression, one can be moved in the other's team, since players in the same team have the same progression.

Also, every team is identified by an integer id.

## TeamProgression
`TeamProgression` objects stores information about a team. Furthermore, `TeamProgression` is used by the API to cache team information from the database. Thus, it can be used, for example, to get the components of a team.  
`TeamProgression` has plenty of useful methods, which this page cannot cover all. Check them out on its [Javadoc page](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/database/TeamProgression.html).

The method [``]() is used to get a player team `TeamProgression` associated to 