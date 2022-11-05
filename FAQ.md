# Frequently Asked Questions

* [I'm having some troubles, where can I ask for help?](#im-having-some-troubles-where-can-i-ask-for-help)
* [What's the best way to use UltimateAdvancementAPI?](#Domanda)
* [A new Minecraft version just come out, when will UltimateAdvancementAPI be ready for the new version?](#Domanda)
* [Why does I get a `APINotInstantiatedException`?](#Domanda)
* [Why can't I see my advancements?](#Domanda)
* [Can I customize or translate the announce message of an advancement?](#Domanda)
* [How much can I customize toast messages? Can I remove the "Advancement Made!" message?](#Domanda)
* [Is Adventure compatible with UltimateAdvancementAPI?](#is-adventure-compatible-with-ultimateadvancementapi)
* [Can I open the advancement tab to the players?](#Domanda)
* [Can I remove vanilla advancements?](#Domanda)
* [How can I hide a root advancement?](#Domanda)
* [Can I choose the order in which advancement tabs are displayed?](#Domanda)
* [What is the `.libs` folder?](#Domanda)
***

## I'm having some troubles, where can I ask for help?

If you're having troubles using the API feel free to open a post in the [`help-developing` forum channel on Discord](https://discord.gg/CKGfMNf75F).
You can also open an issue here on GitHub.  
<br>

## What's the best way to use UltimateAdvancementAPI?
> **Disclaimer:** this answer reflects the creators personal opinion about using the API. This is NOT the only possible way to use it!

The best way to start a new project should be using the [official generator](https://generator.escanortargaryen.ga/UltimateAdvancementAPI/) to create your advancement through a graphical GUI. This often helps choosing the graphical aspects (like the positioning) of the advancements and speeds up the process of creating the classes for the different advancements.  
If you don't want to use the generator, we recommend creating a different class *per* advancement. This usually helps keeping code more readable and clear.

Always listen to **both** [`PlayerLoadingCompletedEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/events/PlayerLoadingCompletedEvent.html) and [**`PlayerLoadingFailedEvent`**](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/events/PlayerLoadingFailedEvent.html). Loading a player from the database can **always fail** (even though it's rare) and this situation should be handled correctly.  
Also, **NEVER** use `PlayerJoinEvent` to show an advancement tab to a player, always use the `PlayerLoadingCompletedEvent`.

Events should be registered using the [`Advancement#registerEvent`](https://frengor.com/javadocs/UltimateAdvancementAPI/latest/com/fren_gor/ultimateAdvancementAPI/advancement/Advancement.html#registerEvent(java.lang.Class,org.bukkit.event.EventPriority,java.util.function.Consumer)) method. This registers the event(s) using the [EventManagerAPI](https://github.com/frengor/EventManagerAPI) library, which facilitates the handle of events and allows listeners to be automatically unregistered when the advancement tab is disposed. You can read more about it on [this wiki page](https://github.com/frengor/UltimateAdvancementAPI/wiki/AdvancementTab#eventmanager).  
<br>

## A new Minecraft version just come out, when will UltimateAdvancementAPI be ready for the new version?

## Why does I get a `APINotInstantiatedException`?

## Why can't I see my advancements?

## Can I customize or translate the announce message of an advancement?

## How much can I customize toast messages? Can I remove the "Advancement Made!" message?

## Is [Adventure](https://github.com/KyoriPowered/adventure) compatible with UltimateAdvancementAPI?

## Can I open the advancement tab to the players?

## Can I remove vanilla advancements?

## How can I hide a root advancement?

## Can I choose the order in which advancement tabs are displayed?

## What is the `.libs` folder?


