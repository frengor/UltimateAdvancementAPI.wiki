Visibility
Ogni advancement può essere mostrato o nascosto ad un player, questo viene deciso nel metodo isVisible() che può essere sovrascritto e di conseguenza modificato. Oppure è possibile creare un' interfaccia che estende IVisibility per creare uno standard di visibilità  
Alcune interfacce sono messe a disposizione e possono facilitare la gestione della visibilità:  
HiddenVisibility - l' advancement è visibile Se la progressione dell' advancement è maggiore di 0 o è stato completato  
ParentGrantedVisibility - l' advancement è visibile Se il Parent o i Parents dell' advancement sono mostrati  
VanillaVisibility - l' advancement è visibile se il parent o il grandparent sono visibili  
Se non si estende nulla o non viene sovrascritto il metodo, l' advancement risuliterà sempre visibile
