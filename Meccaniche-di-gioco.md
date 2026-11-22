## Meccaniche

### Esplorazione della mappa

La mappa è composta da nodi collegati e l’avanzamento è gestito dalla classe AvanzamentoCapitolo.

* La partita inizia dal nodo di partenza.
* Dopo aver completato un nodo, diventano accessibili i nodi collegati.
* Se sono disponibili più collegamenti, il giocatore sceglie quale percorso seguire. I percorsi possono ricongiungersi.

Le tre tipologie di nodo implementate sono: 
* **Nodo combattimento** -> dove avviene lo scontro.
* **Nodo checkpoint** -> salvataggio, rigenerazioneIntegrità e negozio.
* **Nodo boss** -> implementazione di nodo combattimento, distingue il nodo ma non aggiunge regole.

### Combattimento a turni

Scontro gestisce i turni del giocatore e dei nemici, all’inizio dello scontro la CPU viene ripristinata, lo scudo azzerato e le abilità rese pronte.
Durante il proprio turno:

* Il giocatore può usare le abilità equipaggiate nel deck, se sono pronte e ha abbastanza CPU.
* La CPU si rigenera a ogni turno. L’integrità si rigenera in base ai bonus ottenuti.
* Dal secondo turno in poi, le ricariche delle abilità avanzano.

Quando il giocatore termina il turno, agiscono i nemici ancora in combattimento. Lo scontro finisce con la vittoria quando non rimangono nemici mentre se l’integrità del giocatore scende a zero, finisce con la sconfitta. I nemici sconfitti assegnano Frammenti Dati spendibii nei checkpoint.

### Comportamento dei nemici

Ogni nemico agisce secondo il comportamento assegnato alla sua definizione.

* ComportamentoAssalto attacca il giocatore.
* ComportamentoSabotaggio attacca e brucia CPU.
* ComportamentoSupporto protegge con uno scudo un alleato con metà integrità o meno, se la sua ricarica è terminata; altrimenti attacca.
* ComportamentoBoss attacca a ogni turno, genera uno scudo ogni tre turni e raddoppia il danno quando gli resta metà integrità o meno.

Il livello di un nemico dipende dal rango assegnato al nodo combattimento e dal livello di Anomalia del giocatore.

### Processi innocui

Durante uno scontro il giocatore può assorbire o eliminare un processo innocuo. Ogni scelta applica effetti diversi, mostrati nella schermata.

Se il processo non viene gestito, il suo contatore diminuisce alla fine del turno dei nemici. Quando arriva a zero, il processo decade e viene sostituito dal nemico associato.

### Safe Room e progressione

Nella Safe Room il giocatore può spendere Frammenti Dati per acquistare abilità e aumentare il livello di Anomalia.

* Le abilità acquistate entrano nello zaino e possono essere equipaggiate nel deck. Il deck contiene al massimo quattro abilità.
* Aumentare il livello di Anomalia ha un costo fisso in Frammenti Dati e dà un bonus all'integrità massima.
* L’aumento di Anomalia propone un talento casuale per ogni ramo. Il talento impatterà in modo diverso sulle statistiche del giocatore a seconda del ramo.

### Checkpoint e sconfitta

Al primo ingresso nel checkpoint viene ripristinata tutta l’integrità e il nodo diventa il punto di respawn. 

Dopo una sconfitta:

1. Il giocatore riparte dall’ultimo checkpoint; prima di raggiungerne uno, il respawn è al nodo iniziale.
1. Perde metà di tutti i suoi Frammenti Dati.
1. Perde le abilità acquistate durante la partita, ma conserva quelle iniziali.
1. Mantiene il livello di Anomalia e i talenti appresi.
1. I nodi completati dopo il checkpoint vengono resettati.