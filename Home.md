# Wiki di Anomalia

Anomalia è un RPG a turni ambientato in una rete informatica. Il giocatore controlla Soggetto_Zero, un'IA che che si muove tra i sistemi della rete, affronta processi ostili e diventa sempre più potente mentre avanza attraverso i capitoli della storia: ognuno di questi è un mappa a nodi (combattimento, checkpoint, boss).

## Obiettivo del progetto

È un RPG tattico a turni con elementi roguelite a tema sci-fi digitale. Il gioco cerca di rendere importanti le scelte tattiche e la gestione delle risorse: durante gli scontri bisogna usare la CPU, scegliere le abilità e tenere conto dei tempi di ricarica; la progressione si basa su Frammenti Dati, livello di Anomalia e talenti. I checkpoint permettono di ripartire dopo una sconfitta, conservando talenti e livello di Anomalia ma perdendo le abilità acquistate e parte delle risorse.

## Caratteristiche principali

* **Esplorazione:** il giocatore avanza su una mappa a nodi. Quando un nodo offre più collegamenti, può scegliere quale percorso seguire; i percorsi possono ricongiungersi più avanti.
* **Combattimento:** il combattimento a turni si svolge tramite le abilità (che consumano CPU e devono ricaricarsi). Il giocatore sceglie come agire e poi affronta il turno dei nemici.
* **Scelte durante gli scontri:** i processi innocui non attaccano il giocatore, possono essere assorbiti o eliminati. Le due azioni hanno effetti diversi; se il processo decade, compare un nemico al suo posto.
* **Progressione del personaggio:** i Frammenti Dati servono per acquistare nuove abilità e aumentare il livello di Anomalia. Ogni aumento di livello consente di scegliere un talento tra quelli proposti per potenziare in modo permanente le statistiche del giocatore.
*  **Gestione delle abilità:** le abilità acquistate possono essere usate equipaggiandole nel deck (per un massimo 4 abilità totali).
*  **Checkpoint e sconfitta:** il checkpoint permette di ripartire dopo una sconfitta. Si perdono le abilità acquistate e metà dei Frammenti Dati, mentre livello di Anomalia e talenti restano.
*  **Salvataggio:** la partita viene salvata in formato JSON e può essere ripresa dal menu.

### Prerequisiti:
Java 25 
Gradle

### Istruzioni
`git clone https://github.com/filippodinaso/Anomalia/`
`cd Anomalia`
### Build del progetto
`./gradlew build`
### Esecuzione
`./gradlew run`