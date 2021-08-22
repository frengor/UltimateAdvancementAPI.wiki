* [What is an unredeemed advancement?](./Unredeemed-Advancements#what-is-an-unredeemed-advancement)
  * [A bit of background](./Unredeemed-Advancements#a-bit-of-background)
  * [How unredeemed advancement works](./Unredeemed-Advancements#how-unredeemed-advancement-works)
* [Unredeemed advancements API](./Unredeemed-Advancements#unredeemed-advancements-api)
***

### What is an unredeemed advancement?
When an advancement is granted to a team while no one of that team is online, it becomes unreedemed.  

> This situation can happen, for example, if an advancement requires to make a tree grows. Since the tree can grow when everyone is offline, in this case it would become unredeemed.

#### A bit of background
Usually, when an advancement is granted the method [`Advancement#onGrant(Player player, boolean giveRewards)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#onGrant-org.bukkit.entity.Player-boolean-) gets called. That will handle the granting, so it will print the announce message to everybody, send the toast notification and call [`Advancement#giveReward(Player player)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#giveReward-org.bukkit.entity.Player-).  
However, calling `onGrant(...)` is not possible if the player completing the advancement is offline, because the `Player` object is not available.  
Here, unredeemed advancements comes into play.

#### How unredeemed advancement works
If no team members are online, when a granting occours the `onGrant(...)` method is not called. Instead, the advancement is set unredeemed.  
This way, the advancement for that team will result granted (the current criteria is equal to the maximum criteria), but the `onGrant(...)` method has not been called yet. It will be called when a player of that team joins the server.

This way advancement progressions can be safely updated even if players are offline (remember to load them via `UltimateAdvancementAPI#loadOfflinePlayer(UUID uuid)` before doing the update).

> Note that an unredeemed advancement is automatically unset unredeemed when a player of the team joins.

### Unredeemed advancements API
* [`UltimateAdvancementAPI#setUnredeemed(...)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#setUnredeemed-com.fren_gor.ultimateAdvancementAPI.advancement.Advancement-java.util.UUID-boolean-java.util.function.Consumer-) - Sets an advancement unredeemed for a team;
* [`UltimateAdvancementAPI#unsetUnredeemed(...)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#unsetUnredeemed-com.fren_gor.ultimateAdvancementAPI.advancement.Advancement-java.util.UUID-java.util.function.Consumer-) - Remove the unredeemed status to the advancement for a team;
* [`UltimateAdvancementAPI#isUnredeemed(...)`](https://frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#isUnredeemed-com.fren_gor.ultimateAdvancementAPI.advancement.Advancement-java.util.UUID-java.util.function.Consumer-) - Gets whether an advancement is unredeemed for a team.