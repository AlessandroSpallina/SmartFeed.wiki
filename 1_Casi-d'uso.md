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
    * Lingua (opzionale)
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

## 3) Mapping identità-interessi
**Portata:** Identity Node

**Livello:** Obiettivo utente

**Attore primario:** InfoColumn (dopo caso d'uso #2)

**Parti interessate e interessi:**
  * _Utente-Turista_: Vuole ricevere sulla colonnina un feed in funzione dei propri inseressi
  * _InfoColumn_: Vuole conoscere gli interessi dello specifico turista

**Pre-condizioni:** L'utente deve essere già registrato, deve aver già inserito degli interessi, deve essere riconosciuto da una InfoColumn connessa al sistema

**Garanzia di Successo:** L'InfoColumn è in grado di ricercare sul sistema dei feed in funzione degli interessi del turista

**Scenario principale di successo:**
1. L'InfoColumn invia all'Indentity node l'username del turista riconosciuto
2. L'Identity node verifica l'avvenuta registrazione dell'utente e presenza in memoria degli interessi
3. L'Identity node restituisce gli interessi dell'utente all'InfoColumn

**Frequenza di ripetizione:** Illimitata

## 4) Mapping interesse-feed
**Portata:** FeedProvider

**Livello:** Obiettivo utente

**Attore primario:** InfoColumn (dopo caso d'uso #3)

**Parti interessate e interessi:**
  * _Utente-Turista_: Vuole ricevere sulla colonnina un feed in funzione dei propri inseressi
  * _InfoColumn_: Vuole ricevere le informazioni di mostrare in output al turista riconosciuto

**Pre-condizioni:** L'utente deve essere già registrato, deve aver già inserito degli interessi, deve essere riconosciuto da una InfoColumn connessa al sistema, l'InfoColumn ha già effettuato la routine per conoscere gli interessi dell'utente

**Garanzia di Successo:** L'InfoColumn è in grado di mostrare all'utente i feed ricevuti

**Scenario principale di successo:**
1. L'InfoColumn invia al FeedProvider un interesse con i dati relativi (es. [{"tag":"weather", "args":["city":["catania"]]}])
2. Il FeedProvider inoltra a Redis la richiesta di "get" con la giusta chiave  del formato <città+|+tag> (es. get("catania|weather")
3. Redis ritorna il dato strutturato se presente
4. FeedProvider ritorna il dato strutturato alla colonnina (es. {"status":"success","message":["tag":"weather", "feed":[...]]})

**Frequenza di ripetizione:** Illimitata

## 7) Scraping RESTful API
**Portata:** FeedProducer

**Livello:** Obiettivo utente

**Attore primario:** FeedProducer

**Parti interessate e interessi:**
  * _FeedProducer_: Vuole produrre dati da inviare a Redis

**Pre-condizioni:** L'amministratore di sistema deve avere configurato correttamente lo scraper

**Garanzia di Successo:** Redis riceve dati periodicamente

**Scenario principale di successo:**
1. Lo scraper schedula in base alla configurazione i job (frequenza di aggiornamento, argomenti)
2. Lo scraper (scheduler) allo scadere dei timer esegue le funzioni impostate dallo scraper (metodi, funzioni)
3. Lo scraper (api_class) esegue la request HTTP al data source di riferimento ed esegue il parsing della risposta, producendo un dato strutturato
4. Lo scraper (repository) inserisce su Redis il dato risultato alla chiave (citta|tag) seguendo il formato standard

**Frequenza di ripetizione:** Illimitata
