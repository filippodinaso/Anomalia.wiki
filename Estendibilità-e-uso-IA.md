# Estendibilità

La struttura permette di aggiungere nuovi contenuti e meccaniche intervenendo nelle classi che ne gestiscono la definizione e l’esecuzione:

* Nuovi tipi di nodo: si può creare, per esempio, un NodoDialogo estendendo Nodo, per parlare con il Creatore e far proseguire la trama. Per inserirlo nel gioco bisogna aggiungerne la visualizzazione in MappaView e la gestione in GestoreSchermate; se il dialogo prevede scelte, si può aggiungere un controller per applicarle alla partita.
* Nuove abilità: si aggiungono in ContenutiAbilità. Le abilità iniziali vanno aggiunte nell’arsenale iniziale mentre quelle acquistabili nel catalogo del negozio. Una nuova abilità può combinare bersagli ed effetti già disponibili.
* Nuovi effetti: effetti non ancora presenti si possono aggiungere tramite un’implementazione di Effetto.
* Nuovi bersagli: si possono creare nuove implementazioni di Bersaglio. Ad esempio, un bersaglio automatico, come il nemico con meno integrità, può usare i dati già disponibili; per bersagli che permettano di selezionare bersagli multipli servirebbero modifiche alla logica e alla schermata.
* Nuovi comportamenti: si può implementare Comportamento per creare nuovi comportamenti per i nemici e associarli alla loro definizione, o anche ampliare i comportamenti attuali.
* Nuovi talenti e rami: i talenti si aggiungono in ContenutiTalenti, associando loro un ramo e una lista di effetti. Un nuovo ramo richiede un valore nell'enum Ramo.
* Nuovi processi innocui: si possono aggiungere nuove definizioni in ContenutiInnocui, specificando effetti dell’assorbimento e dell’eliminazione, durata e nemico generato al decadimento.
* Nuovi nemici: si possono aggiungere nuove definizioni in ContenutiNemici, associando al nemico i valori di integrità e ricompensa, calcolati con Scaling, e il comportamento da usare.
* Nuovi capitoli: si può creare una nuova implementazione di DefinizioneCapitolo e registrarla in RegistroCapitoli.
* Nuove interfacce: dominio e logica possono essere riutilizzati, tuttavia servono schermate e un coordinatore per la nuova piattaforma.

# Uso di strumenti di AI

L’AI è stata utilizzata come supporto allo studio, alla code review, alla revisione dei commenti e alla documentazione del progetto.

Utilizzati ChatGPT e Gemini per:

* comprendere e chiarire concetti teorici;
* supporto nell'individuazione di bug;
* trovare spunti per i nomi dei contenuti del gioco;
* supporto nella revisione commenti.

Utilizzato Claude per:

* consultare e chiarire la teoria del corso, in particolare sui design pattern e sulle best practice;
* generare codice ripetitivo;
* chiarire errori di compilazione.

