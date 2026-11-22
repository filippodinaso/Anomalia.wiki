# Dati e Salvataggi

## Organizzazione dei dati salvati

Lo stato della partita è diviso in due parti:

- **IstantaneaGiocatore** salva integrità e statistiche, CPU, bonus, livello di Anomalia, Frammenti Dati, talenti e abilità sbloccate o equipaggiate.
- **StatoCapitolo** salva l’identificativo del capitolo, il nodo attuale, il checkpoint di respawn e i nodi completati.

**StatoPartita** riunisce queste due parti. Le abilità e i capitoli non vengono copiati nel salvataggio: vengono identificati tramite ID e recuperati dai registri quando si carica la partita.

## Salvataggio

**RepositoryPartite** definisce le operazioni di salvataggio e caricamento. **RepositoryPartiteJson** le realizza scrivendo lo stato in formato JSON, con Gson, nel file _salvataggio.json_ nella directory da cui viene avviato il programma. Ogni salvataggio sovrascrive il file precedente.

Il salvataggio viene aggiornato quando si torna all’Hub, si entra in un checkpoint o si effettuano operazioni nella Safe Room. Durante uno scontro non vengono salvati i singoli turni: se il programma viene chiuso prima della sua conclusione, si riparte dall’ultimo salvataggio.

## Caricamento

Quando si continua una partita, il programma legge il JSON e ricostruisce lo stato del giocatore e del capitolo. Le abilità vengono recuperate dai loro ID usando il registro corrente; la mappa viene ricreata dalla definizione del capitolo e la posizione e i nodi completati vengono ripristinati usando i rispettivi ID.
I talenti appresi vengono ripristinati senza applicarne di nuovo gli effetti, perché i relativi valori sono già compresi nelle statistiche salvate. Se il salvataggio non esiste o risulta vuoto, incompleto o non coerente con i dati richiesti dal gioco, il caricamento segnala un errore.
