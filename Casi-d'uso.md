## Indice dei Casi d'uso
1. Registrazione utente + inserimento interessi [Identity Node]
2. Mapping volto-identità [InfoColumn]
3. Mapping identità-interessi [Identity Node]
4. Mapping interesse-feed [FeedProvider]
5. Raccolta metriche a fini statistici [FeedProvider]
6. Scraping RSS [FeedProducer]
7. Scraping RESTful API [FeedProducer]

***

Di seguito i casi d'uso formato esteso, scritti durante le fasi di analisi delle varie iterazioni

## 1) Registrazione Utente
**Portata:** Identity Node

**Livello:** Obiettivo utente

**Attore primario:** Utente-Turista (sinonimi)

**Parti interessate e interessi:**
  * _Utente-Turista_: Vuole registrare la propria identità presso il sistema

**Pre-condizioni:** Nessuna

**Garanzia di Successo:** Il sistema conosce l'utente

**Scenario principale di successo:**
1. Il turista che si recherà (o è già) in una smart city supportata da smart feed viene informato della possibilità di registrarsi al servizio sulla piattaforma adeguata (es. sito web comunale)
2. Il turista inserisce:
    * Il proprio nome e cognome, oppure un nickname
    * Data di nascita (opzionale)
    * Sesso (opzionale)
    * Numero di telefono (opzionale)
    * Email (opzionale)
3. Il turista inserisce una password
4. Il turista inserisce un selfie
5. Il turista invia la richiesta

**Frequenza di ripetizione:** Una tantum

## 1a) Inserimento interessi e dati relativi
**Portata:** Identity Node

**Livello**: Obiettivo utente

**Attore primario:** Utente-Turista

**Parti interessate e interessi:**
  * _Utente-Turista_: Vuole inserire i propri interessi in modo da poter interagire con il sistema

**Pre-condizioni:** L'utente deve essere già registrato

**Garanzia di Successo:** Il sistema conosce gli interessi dell'utente

**Scenario principale di successo:**
1. Il turista si autentica sulla piattaforma adeguata
2. Il turista seleziona una lista di interessi (tag) forniti dalla piattaforma. 
3. Per ogni interesse, potrebbero essere necessarie delle informazioni aggiuntive, l'utente inserisce i campi richiesti dallo specifico interesse scelto
4. Il turista invia la richiesta di salvataggio

**Esempio:**

a) L'utente seleziona gli interessi #musei e #trasporti-extraurbani

b) Il tag #musei non necessita informazioni aggiuntive

c) Il tag #trasporti-extraurbani necessita le seguenti informazioni aggiuntive:
  * Città di provenienza
  * Giorno e orario stimato di rientro in città di provenienza
  * Mezzo di Trasporto (e azienda) da utilizzare

