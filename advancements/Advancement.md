The `Advancement` class is the parent class of every advancement. It provides the basic methods and fields to work with advancements. It is extended **only** by [`RootAdvancement`](./RootAdvancement) and [`BaseAdvancement`](./BaseAdvancement),
no other class can extend it. This makes sure the only possible types of `Advancement`s are those two. Every other advancement child class extends [`RootAdvancement`](./RootAdvancement) or [`BaseAdvancement`](./BaseAdvancement).

[[/images/1.png|png]] [[/images/3.png|png]]

> Two example advancements

Let's go over what information `Advancement` class stores/provides (so, which properties every advancement has):
* A unique namespaced key (i.e. "advtab1:myadvancement"), which identifies the advancement and is stored into an `AdvancementKey` instance. It is composed by a namespace (the part before colon `:`), which is the namespace of the advancement tab, and a key (the part after colon `:`). So, for example, an advancement with namespaced key "mytab:myadv" is an advancement inside "mytab" tab and with "myadv" key. Also, every advancement inside a tab must have a unique key. Note that the namespaced key is not visible to the players in the advancement GUI.
* An [`AdvancementDisplay`](./AdvancementDisplay) instance, which describes the advancement visual information like title, description, icon and position in the GUI.
* The maximum criteria. The criteria is a positive integer which describes how many times the advancement action should be done. For example, in order to have granted an advancement that requires to mine some stone and has a maximum criteria of 10, the players have to mine 10 stone blocks. Visually, it is the white number in the image after the slash `/` (the number before it is the player progression):  
  [[/images/3.png|png]] (TODO: fix image)

Also, `Advancement` class provides some useful methods:
* [`isVisible(...)`](https://www.frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#isVisible-com.fren_gor.ultimateAdvancementAPI.database.TeamProgression-) handles whether the advancement is visible to a player or not. It is the core of the [Advancement Visibility System](./Advancement-Visibility-System), check out its page for more information. 
* [`registerEvent(...)`](https://www.frengor.com/javadocs/UltimateAdvancementAPI/build-server/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#registerEvent-java.lang.Class-org.bukkit.event.EventPriority-java.util.function.Consumer-) is a shortcut for `advancementTab.getEventManager().register(...)`. So it is useful to register advancement-related events.