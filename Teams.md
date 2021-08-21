Teams are one of the core features of UltimateAdvancementAPI. Teams are used everywhere, for example, advancement progressions are saved per-team.  
Until now teams were not mentioned in the wiki to keep things simple, but to achieve the full potential of the API they are needed.

### How teams work
By default, every player is in their own team, containing only they. When a new player joins, a new team is created and the player gets added to it.

Every player progression, as said before, is saved per-team. Thus, by default, every player has "their own advancement progression". If two players must have the same progression, one can be moved in the other's team, since players in the same team have the same progression.

Also, every team is identified by an integer id.

## TeamProgression
`TeamProgression` objects stores information about a team. Furthermore, `TeamProgression` is used by the API to cache team information from the database. Thus, it can be used, for example, to get the components of a team.  
`TeamProgression` has plenty of useful methods, which this page cannot cover all. Check them out on its [Javadoc page](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/database/TeamProgression.html).

The method [`UltimateAdvancementAPI#getProgression(Player player)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#getProgression-org.bukkit.entity.Player-) is used to get the `TeamProgression` of a player team. However, if that player is not online, a `UserNotLoadedException` will be thrown.  
To avoid this, the player information have to be loaded from the database. This is done through [`UltimateAdvancementAPI#loadOfflinePlayer(UUID uuid)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#loadOfflinePlayer-java.util.UUID-). This will load the player from the database and will keep they loaded even if the player logs off. So, after having done with the `TeamProgression`, always remember to unload they using [`UltimateAdvancementAPI#unloadOfflinePlayer(UUID uuid)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#unloadOfflinePlayer-java.util.UUID-).

This operation can be automated prividing a [`CacheFreeingOption`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/database/CacheFreeingOption.html):  
[`UltimateAdvancementAPI#loadOfflinePlayer(UUID uuid, CacheFreeingOption option, Consumer<ObjectResult<TeamProgression>> action)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#loadOfflinePlayer-java.util.UUID-com.fren_gor.ultimateAdvancementAPI.database.CacheFreeingOption-java.util.function.Consumer-)).  
It is used to choose what will be done with the loaded player. It can be:

1. Loaded but not cached (`CacheFreeingOption#DONT_CACHE()`)
2. Loaded and automatically unloaded after a certain amount of ticks (`CacheFreeingOption#AUTOMATIC(Plugin requester, long ticks)`)
3. Loaded and kept in cache until a manual unload happens (`CacheFreeingOption#MANUAL(Plugin requester)`)

> Note that the third option is the one used by the simpler version of the method (`UltimateAdvancementAPI#unloadOfflinePlayer(UUID uuid)`).

The last parameter to pass is a `Consumer<ObjectResult<TeamProgression>>`, which provides the code that will be run when the loading will be completed (it can be put to `null` if no particular code is ment to be pass here). This is useful with the `CacheFreeingOption#DONT_CACHE()` option to retirve the `TeamProgression` object.  
To go a bit deeper, the `ObjectResult<TeamProgression>` object holds the result of the request to the database, so whether it failed and the `TeamProgression` in case of success.  

**Example usage**:
```java
// This prints on console the uuid of every team component

// uuid of a random player (suppose they to be offline)
UUID uuid = UUID.fromString("831e3f14-b54d-47fe-bd4e-06d9e6ce681b");
api.loadOfflinePlayer(uuid, CacheFreeingOption.DONT_CACHE(), result -> {
    if (result.isExceptionOccurred()) {
        result.getOccurredException().printStackTrace();
    } else {
        TeamProgression progression = result.getResult();
        progression.forEachMember(memberUUID -> {
            System.out.println(memberUUID);
        });
    }
});
```

### Team events
There are some events related to teams, listed here down below:
* [`TeamLoadEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/events/team/TeamLoadEvent.html)
* [`TeamUnloadEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/events/team/TeamUnloadEvent.html)
* [`TeamUpdateEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/events/team/TeamUpdateEvent.html)

## TeamProgression Best Practices
Due to the fact `TeamProgression` is used by the caching system, there are some limitations on its usage:
* TODO
* TODO