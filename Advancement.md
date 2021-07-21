## Advancement
Advancement is an abstract class, it can't be extended but is it is important to undestand how this API works

Ogni advancement ha una advancement key univoca, formata da "nome_tab:id_advancement".

La parte visibile dell' advancement viene descritta nella classe dell' AdvancementDisplay; per saperne di più visita questa pagina.

Il maxCriteria indica quante volte deve esser fatta un'azione o una quantità di qualcosa. Di solito viene mostrato dopo il titolo dell' andvancement, se visibile, perchè quando questo valore è settato su 1, non viene mostrato nulla.

maxCriteria at 1:
[[/images/1.png|png]]

maxCriteria at 3:
[[/images/3.png|png]]

Per la gestione degli eventi e per gestire l' avanzamento dell' advancement si utilizza l'api degli eventi EventAPI (link alla pagina)

Visibility
Ogni advancement può essere mostrato o nascosto ad un player, questo viene deciso nel metodo isVisible() che può essere sovrascritto e di conseguenza modificato. Oppure è possibile creare un' interfaccia che estende IVisibility per creare uno standard di visibilità  
Alcune interfacce sono messe a disposizione e possono facilitare la gestione della visibilità:  
HiddenVisibility - l' advancement è visibile Se la progressione dell' advancement è maggiore di 0 o è stato completato  
ParentGrantedVisibility - l' advancement è visibile Se il Parent o i Parents dell' advancement sono mostrati  
VanillaVisibility - l' advancement è visibile se il parent o il grandparent sono visibili  
Se non si estende nulla o non viene sovrascritto il metodo, l' advancement risuliterà sempre visibile


rootadvancement:

the rootadvancement is the main advancement, where all the others gradually connect. it is present only once for each tab
Al suo interno si trova il path per il backgound del tab.
Ad esempio per settare la texture del blocco di stone:
"textures/block/stone.png"

La texture può variare in base alle texture pack del player.

un piccolo esempio di come usare i rootadvancement

```java
AdvancementDisplay rootDisplay = new AdvancementDisplay(Material.GRASS, "Example root", AdvancementFrameType.TASK, false, false, 0, 0, "description");

root = new RootAdvancement(advancementTab, "root", rootDisplay, "textures/block/stone.png");
```

BaseAdvancement
Il base advancement definisce un classico advancement con tutte le sue funzionalità

Un esempio:

```java
public class Pickaxe extends BaseAdvancement implements ParentGrantedVisibility {
    public Pickaxe(@NotNull AdvancementTab advancementTab, @NotNull String key, @NotNull AdvancementDisplay display, @NotNull Advancement parent) {
        super(advancementTab, key, display, parent);

        registerEvent(CraftItemEvent.class, e -> {
            Player p = (Player) e.getWhoClicked();
            if (isVisible(p) && !isGranted(p) && e.getRecipe().getResult().getType() == Material.STONE_PICKAXE) {
                incrementTeamCriteria(p);
            }
        });

    }

    @Override
    public void giveReward(@NotNull Player player) {
        //things
    }
}
```


