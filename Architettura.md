# Struttura MVC

## 1. Model (Dominio)

Contiene lo stato della partita e le regole che determinano come cambia durante il gioco. Nel progetto è composto dalle classi di `dominio` e da alcune classi di `logica`.

* **Giocatore, Nemico e ProcessoInnocuo**: rappresentano i personaggi e i processi coinvolti nella partita.
* **Abilità, Effetto e implementazioni**: definiscono le azioni disponibili e i loro effetti, come infliggere danno, curare o modificare le statistiche.
* **MappaCapitolo, Nodo e AvanzamentoCapitolo**: rappresentano la mappa, i collegamenti tra i nodi e lo stato di avanzamento.
* **Partita, Scontro e Negozio`**: gestiscono le regole e le fasi principali della partita, dei combattimenti e degli acquisti.

## 2. View (Visualizzazione)

È responsabile dell’interfaccia grafica e mostra al giocatore lo stato della partita. Le schermate sono realizzate con JavaFX.

* **SchermataMenu**: mostra le opzioni per iniziare/continuare una partita.
* **SchermataHub**: mostra le statistiche del giocatore e la mappa del capitolo.
* **MappaView**: rappresenta graficamente i nodi e i collegamenti della mappa.
* **SchermataArena**: mostra lo scontro, i nemici, i processi innocui e le azioni disponibili.
* **SchermataSafeRoom**: mostra le opzioni per acquistare abilità, scegliere talenti e modificare il deck.
* **FormattatoreEventi**: trasforma gli eventi del gioco in messaggi da mostrare nel log dello scontro.
* **anomalia.css**: definisce lo stile grafico delle schermate.
* **GestoreSchermate**: coordina la navigazione tra le schermate JavaFX e mantiene il riferimento alla partita corrente.

## 3. Controller (Logica di Controllo)

I controller ricevono le richieste delle schermate e le inoltrano alle classi che gestiscono le regole del gioco.

* **ControllerPartita**: avvia, carica e salva la partita; gestisce l’ingresso nei nodi e l’avanzamento.
* **ControllerScontro**: coordina le azioni dello scontro e comunica alla partita la vittoria o la sconfitta.
* **ControllerSafeRoom**: gestisce gli acquisti, la scelta dei talenti e la modifica del deck.

# Design Pattern Utilizzati

* **Strategy Pattern:** Comportamento permette di assegnare comportamenti diversi ai nemici. Le implementazioni sono ComportamentoAssalto, ComportamentoSabotaggio, ComportamentoSupporto e ComportamentoBoss.
* **Factory:** FabbricaScontri crea gli scontri a partire dal giocatore, dal nodo e dai registri dei contenuti. FabbricaComportamento crea il comportamento associato al nemico in base al suo livello.
* **Repository (pattern architetturale):** RepositoryPartite definisce le operazioni di salvataggio e caricamento; RepositoryPartiteJson le realizza usando un file JSON.
* **Registry:** le interfacce RegistroAbilità, RegistroNemici, RegistroInnocui e RegistroTalenti definiscono l’accesso ai contenuti tramite identificativo. ContenutiDiBase riunisce i registri usati dal gioco.
* **Builder Pattern:** La classe annidata "Costruttore" all'interno di MappaCapitolo permette di comporre la mappa passo passo, aggiungendo nodi, partenza e collegamenti.

# Registri e contenuti

I registri definiscono come la logica accede ai contenuti tramite un ID. Le interfacce RegistroAbilità, RegistroNemici, RegistroInnocui e RegistroTalenti separano questa ricerca dalle definizioni concrete.

ContenutiAbilità, ContenutiNemici, ContenutiInnocui e ContenutiTalenti implementano i rispettivi registri e raccolgono i dati dei contenuti disponibili: abilità e costi, nemici e valori, processi innocui e relativi effetti, talenti e potenziamenti. ContenutiDiBase riunisce questi registri e li fornisce all’applicazione.

Anche i capitoli sono definiti separatamente dalla loro gestione: Capitolo1 fornisce la definizione della mappa, DefinizioneCapitolo stabilisce cosa deve offrire una definizione di capitolo e RegistroCapitoli conserva quelle registrate e crea la mappa richiesta.