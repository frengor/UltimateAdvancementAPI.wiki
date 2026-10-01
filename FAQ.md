# Frequently Asked Questions

* [I'm having some troubles, where can I ask for help?](#im-having-some-troubles-where-can-i-ask-for-help)
* [What's the best way to use UltimateAdvancementAPI?](#whats-the-best-way-to-use-ultimateadvancementapi)
* [A new Minecraft version just come out, when will UltimateAdvancementAPI be ready for the new version?](#a-new-minecraft-version-just-come-out-when-will-ultimateadvancementapi-be-ready-for-the-new-version)
* [Why does I get a `APINotInstantiatedException`?](#why-does-i-get-a-apinotinstantiatedexception)
* [Why can't I see my advancements?](#why-cant-i-see-my-advancements)
* [Can I customize or translate the announce message of an advancement?](#can-i-customize-or-translate-the-announce-message-of-an-advancement)
* [Can I use custom textures for advancement icons?](#can-i-use-custom-textures-for-advancement-icons)
* [How much can I customize toast messages? Can I remove the "Advancement Made!" message?](#how-much-can-i-customize-toast-messages-can-i-remove-the-advancement-made-message)
* [Is Adventure compatible with UltimateAdvancementAPI?](#is-adventure-compatible-with-ultimateadvancementapi)
* [Can I open the advancement GUI to the players?](#can-i-open-the-advancement-gui-to-the-players)
* [Can I remove the vanilla advancements?](#can-i-remove-the-vanilla-advancements)
* [How can I hide a root advancement?](#how-can-i-hide-a-root-advancement)
* [How can I customize advancement tab titles or icons?](#how-can-i-customize-advancement-tab-titles-or-icons)
* [Can I choose the order in which advancement tabs are displayed?](#can-i-choose-the-order-in-which-advancement-tabs-are-displayed)
* [Why does I get a `UserNotLoadedException`?](#why-does-i-get-a-usernotloadedexception)
* [Why does I get a `PacketTooLargeException`?](#why-does-i-get-a-packettoolargeexception)
***

## I'm having some troubles, where can I ask for help?

If you're having troubles using the API feel free to open a post in the [`help-developing` forum channel on Discord](https://discord.gg/CKGfMNf75F).
You can also open an issue here on GitHub.  
<br>

## What's the best way to use UltimateAdvancementAPI?
> [!NOTE]  
> This answer reflects the creators personal opinion about using the API. This is NOT the only possible way to use it!

The best way to start a new project should be using the [official generator](https://generator.devheim.space/) to create your advancement through a graphical GUI. This often helps choosing the graphical aspects (like the positioning) of the advancements and speeds up the process of creating the classes for the different advancements.  
If you don't want to use the generator, we recommend creating a different class *per* advancement. This usually helps keeping code more readable and clear.

Always listen to **both** [`PlayerLoadingCompletedEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/events/PlayerLoadingCompletedEvent.html) and [**`PlayerLoadingFailedEvent`**](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/events/PlayerLoadingFailedEvent.html). Loading a player from the database can **always fail** (even though it's rare) and this situation should be handled correctly.  
Also, **NEVER** use `PlayerJoinEvent` to show an advancement tab to a player, always use the `PlayerLoadingCompletedEvent`.

Events should be registered using the [`Advancement#registerEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#registerEvent(java.lang.Class,org.bukkit.event.EventPriority,java.util.function.Consumer)) method. This registers the event(s) using the [EventManagerAPI](https://github.com/frengor/EventManagerAPI) library, which facilitates the handle of events and allows listeners to be automatically unregistered when the advancement tab is disposed. You can read more about it on [this wiki page](https://github.com/frengor/UltimateAdvancementAPI/wiki/AdvancementTab#eventmanager).  
<br>

## A new Minecraft version just come out, when will UltimateAdvancementAPI be ready for the new version?
We try to publish the update as soon as possible, however it could happen that a release gets delayed a bit. We are currently attending university and we're working on the API in our free time.

Also, UltimateAdvancementAPI can't be updated until:
* Spigot and Paper release.
* All of our dependencies are updated too (mainly [CommandAPI](https://github.com/JorelAli/CommandAPI), they are usually quick with the updates though).  

We may additionally wait a bit to update to see if Mojang releases an hotfix version, since it is happening so much lately.  
<br>

## Why does I get a `APINotInstantiatedException`?
This happens when you're trying to access the API before it gets enabled.

Please check the following 3 things:
* You have `depend: [UltimateAdvancementAPI]` or `softdepend: [UltimateAdvancementAPI]` in your `plugin.yml`.
* If you have JitPack declared in your repositories, make sure to declare the `https://nexus.frengor.com/repository/public/` repository before it!
* Make sure you've followed every step present in the [Installation](https://github.com/frengor/UltimateAdvancementAPI/wiki/Installation) and [Start-Guide](https://github.com/frengor/UltimateAdvancementAPI/wiki/Start-Guide) if you're using the plugin version of the API; [Shadeable-Version](https://github.com/frengor/UltimateAdvancementAPI/wiki/Shadeable-Version) if you're shading.
<br>

## Why can't I see my advancements?
This problem had happened mainly in two cases:
  * The advancement tabs are showed on `PlayerJoinEvent` instead of `PlayerLoadingCompletedEvent`. **Always** use the latter to show tabs, since the player might not be loaded yet.
  * You're using a fork of Spigot or Paper (like Purpur). The only supported server softwares are Spigot and Paper. Other server softwares have not been tested, so the API *may* work, but it's not guaranteed.  
<br>

## Can I customize or translate the announce message of an advancement?
Yes, overriding the method [`getAnnounceMessage`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#getAnnounceMessage(org.bukkit.entity.Player)) in your advancement class:
```java
@Override
public BaseComponent[] getAnnounceMessage(@NotNull Player player) {
    Preconditions.checkNotNull(player, "Player is null.");
    ChatColor color = display.getFrame().getColor();
    return new ComponentBuilder(player.getName() + " ha completato l'obiettivo ")
            .color(ChatColor.WHITE)
            .append(new ComponentBuilder("[")
                            .color(color)
                            .event(new HoverEvent(Action.SHOW_TEXT, display.getChatDescription()))
                            .create()
                    , FormatRetention.NONE)
            .append(display.getChatTitle(), FormatRetention.EVENTS)
            .append(new ComponentBuilder("]")
                            .color(color)
                            .create()
                    , FormatRetention.EVENTS)
            .create();
}
```
<br>

## Can I use custom textures for advancement icons?
Yes, by providing an [ItemStack with custom model data](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/ItemMeta.html#setCustomModelData(java.lang.Integer)) to the `AdvancementDisplay` [builder](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementDisplay.Builder.html#%3Cinit%3E(org.bukkit.inventory.ItemStack,java.lang.String)) or [constructor](https://frengor.com/javadocs/UltimateAdvancementAPI/2.4.0/com/fren_gor/ultimateAdvancementAPI/advancement/display/AdvancementDisplay.html#%3Cinit%3E(org.bukkit.inventory.ItemStack,java.lang.String,com.fren_gor.ultimateAdvancementAPI.advancement.display.AdvancementFrameType,boolean,boolean,float,float,java.util.List)).

Custom model data is a resource pack feature that allows the creation of custom models for items, for more information see [this guide](https://github.com/Simplexity-Development/Custom_Model_Data_Guide).  
<br>

## How much can I customize toast messages? Can I remove the "Advancement Made!" message?
Toast are, sadly, not very customizable. This is a client-side limitation, so we can do nothing about that! The only customizable things are the title, the icon and the frame. The "Advancement Made!", "Goal Reached!" and "Challenge Complete!" messages are NOT removable/editable since they are hardcoded into the client. They are only customizable using a resource pack, which is out of the scope of UltimateAdvancementAPI.

> [!NOTE]  
> Although it is possible to show a multiline message by adding a newline character (`\n`) in the title, the "Advancement Made!", "Goal Reached!" and "Challenge Complete!" messages will still show up:
>
> ![Multiline toast animation](./images/multiline_toast.gif)  
<br>

## Is [Adventure](https://github.com/KyoriPowered/adventure) compatible with UltimateAdvancementAPI?
UltimateAdvancementAPI uses the [Chat Component API](https://www.spigotmc.org/wiki/the-chat-component-api/) (where implemented) to let developers be able to make messages colorable, clickable and hoverable.
Methods which supports the Chat Component API either takes or returns a `BaseComponent[]`.  
Since [Adventure](https://github.com/KyoriPowered/adventure) messages [are serializable](https://docs.adventure.kyori.net/platform/bungeecord.html#component-serializers) into a `BaseComponent[]` using the [`BungeeComponentSerializer#serialize`](https://jd.adventure.kyori.net/platform/text-serializer-bungeecord/latest/net/kyori/adventure/text/serializer/bungeecord/BungeeComponentSerializer.html#serialize(net.kyori.adventure.text.Component)) method, they are supported everywhere the Chat Component API is supported.  
<br>

## Can I open the advancement GUI to the players?
No, this is not possible.  
<br>

## Can I remove the vanilla advancements?
Yes, you can do it by setting `disable-vanilla-advancements: false` in the `config.yml` or using [`UltimateAdvancementAPI#disableVanillaAdvancements`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/UltimateAdvancementAPI.html#disableVanillaAdvancements()) in your plugin.  
<br>

## How can I hide a root advancement?
Root advancements **cannot** be hidden. The reason is that if they get hidden, then the entire tab is hidden in the advancement GUI and you won't be able to see it at all.  
<br>

## How can I customize advancement tab titles or icons?
> [!NOTE]
> Changing the title and icon of advancement tabs (independently from the root advancement) is supported in the 3.0.0 version (currently in beta). See the [`main-3.0.0` branch](https://github.com/frengor/UltimateAdvancementAPI/tree/main-3.0.0) for more information.

The title and icon of advancement tabs are the same as the ones of the tab's root advancement, so in order to change them you need to modify the root's display.  
<br>

## Can I choose the order in which advancement tabs are displayed?
Currently there is no way to control the order of the tabs.  
<br>

## Why does I get a `UserNotLoadedException`?
This happens when the API tries to do operations on a player that has not been loaded yet.  
It usually happens after doing `/reload`. We advise against using that command and to stop and restart the server each time instead. (Read more at https://madelinemiller.dev/blog/problem-with-reload/)  
<br>

## Why does I get a `PacketTooLargeException`?
This happens when a very large packet is sent. The size of a packet depends on many factors, for example the number of advancements to be sent, their titles, descriptions, progressions, etc. Currently, the API tries to reduce the packet size by sending a different packet per tab.  
Check that you haven't used a very big maxProgression and, if possible, decrease it or create more tabs with fewer advancements.  
<br>