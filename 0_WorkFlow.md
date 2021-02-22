## Fase Preliminare - Richiesta approvazione progetto
Si vuole progettare un servizio in grado di fornire un feed personalizzato all'utente utilizzando lo stato dell'arte delle tecniche di riconoscimento della persona (autenticazione) e interazione (input/output) in modo da garantire un'esperienza frictionless e innovativa.

Si pensi di deployare sul territorio una serie di nodi dotati di un adeguato modulo di networking (candidato: esp32), capaci di effettuare attività di riconoscimento facciale della persona che hanno davanti, riconoscimento possibile grazie ad apposito modulo fotocamera (candidato: OV2640/OV3660) e un firmware sviluppato su un framework di face detection and recognition platform (candidato: esp who). 
Assunta la presenza di un device IoT come sopra descritto, provvedendo alla progettazione di un adeguato ecosistema di microservizi, è possibile immaginare uno scenario dove si è in grado di:
* Riconoscere una persona in un ambiente
* Accedere ad un catalogo di dati relativi alla persona riconosciuta
* Ottenere quindi dei feed interattivi personalizzabili
* Fornire all'utente le informazioni ricevute tramite display/altoparlanti integrati nel nodo
* Permettere all'utente l'interazione con il proprio feed tramite touch screen/voce/tastierino
* Open API per l'interazione con l'utente (candidato: arduino/stm32)

## Architettura Proposta in Fase Preliminare
Di seguito riportiamo il design proposto in fase preliminare per l'architettura del software.

Per il caso d'uso riportato si sceglie l'architettura semplificata.

### Generica
![Architettura Generica](https://raw.githubusercontent.com/AlessandroSpallina/SmartFeed/master/res/deployment-model/general-architecture.png)

### Semplificata
![Architettura Semplificata](https://raw.githubusercontent.com/AlessandroSpallina/SmartFeed/master/res/deployment-model/simplified-architecture.png)

## Ideazione SmartFeed
Immaginiamo di calare la suddetta architettura in una smart city e assumiamo in questa sede un contesto applicativo orientato al turismo.
Vorremmo che SmartFeed abbia le seguenti caratteristiche:
* Supporti meccanismi di registrazione in cui è possibile inserire dati del tipo:
  - Nome/Nickname (ID)
  - Dati anagrafici
  - Interessi (Tag: #monumenti, #cucina-tipica, #musei, #gite, #teatro, #eventi-locali, #trasporti, #meteo, #movida)
  - Selfie
* Supporti meccanismi in grado di accettare orari di partenza/rientro in città decisi dall'utente (vedi tag #trasporti).
  - Estensione: "fammi vedere cosa posso fare in città in X ore"
* Sia in grado di fornire un feed personalizzato in funzione della posizione della colonnina basandosi sugli interessi scelti e sulla lingua dell'utente (definita tra i dati anagrafici).
Ad esempio:
  - Monumenti: feed su storia dell'opera, descrizione, critiche, curiosità
  - CucinaTipica: piatti tipici e locali migliori (recensioni) nei pressi della colonnina (feed variabili in funzione dell'orario)
  - Musei: feed su luoghi e orari di apertura dei musei in zona
  - Gite: feed su escursioni/gite/percorsi organizzate nei pressi della colonnina, orari, prezzi, recensioni
  - Teatro: luoghi, prezzi, orari spettacoli in zona
  - EventiLocali: luoghi, data, ora, descrizione
  - Trasporti: orario mezzi, linee, fermate in zona ("ce la faccio a vedere X entro gli orari del mezzo di ritorno?")
  - Meteo: meteo locale in funzione dell'orario
  - Movida: informazioni su vita notturna in zona
* Capacità di fornire un percorso consigliato in funzione degli interessi e degli orari
* Capacità di fornire statistiche di utilizzo

## Indice dei Casi d'uso
1. Registrazione Utente + inserimento interessi [Identity Node]
2. Mapping volto-identità [InfoColumn]
3. Mapping identità-interessi [Identity Node]
4. Mapping interesse-feed [FeedProvider]
5. Raccolta metriche a fini statistici [FeedProvider]
6. Scraping RSS [FeedProducer]
7. Scraping RESTful API [FeedProducer]

## Iterazione 1

### Analisi
Per questa iterazione si sceglie di lavorare con le tecnologie dello stato dell'arte dello sviluppo cloud native (docker).
Si sceglie di utilizzare un [client mqtt](http://mqtt-explorer.com/) (InfoColumn fittizia) in maniera tale da posticipare l'analisi e progettazione delle componenti di IoT.

Si sceglie di lavorare ai seguenti task:
* Dockerize Broker
* Dockerize Identity Node
* Caso d'uso #1-1a, no database (dati su dizionario, in memoria centrale), no gestione selfie (foto), no field validation seria (in http post)

### Progettazione
#### Identity Node
In questa fase si sceglie il linguaggio di programmazione dell'identity node: Golang.
Durante la progettazione del suddetto componente si sceglie di: 
- Non utilizzare un db, si rimanda alle prossime iterazioni per questo
- Non gestire la ricezione dei selfie, si rimanda alle prossime iterazioni per questo
- Tralasciare la validazione dei campi dei dati ricevuti alle prossime iterazioni
* Utilizzare il framework web Gin Gonic
* Strutturare il codebase con il pattern architetturale MVC
* Utilizzare il design patter repository

## Iterazione 2

### Analisi
Si sceglie di sviluppare i seguenti casi d'uso:
* Caso d'uso #3, no gestione mqtt authentication e broker auth configuration (prossime iterazioni)
* Caso d'uso #7, solo feed Meteo, restanti API nelle prossime iterazioni 

### Progettazione
#### Indentity Node
Durante questa fase si assume la corretta configurazione del broker mqtt di autenticazione e autorizzazione dei topic, questo non viene implementato e si rimanda alle iterazioni che guardano verso il deployment.

Viene implementato il pattern request-reply su mqtt al fine di potere soddisfare le richieste dei client, come da caso d'uso #3.

Riportiamo di seguito un overview di funzionamento della sezione di codice sviluppata in questa iterazione:
```
// Il producer mqtt (identity node) riceve richieste su un welcomeTopic fissato,
//   questo è un topic sul quale gli InfoColumn possono fare Publish, ma al quale non
//   possono fare Subscribe, possono quindi scrivere sul topic, ma non leggere i
//   messaggi inviati sul topic; l'unico a poterlo fare è il producer mqtt.
//   Quanto appena detto è possibile grazie ad una gestione dei permessi finemente configurabile
//   see: https://docs.vernemq.com/configuration/file-auth and https://docs.vernemq.com/configuration/db-auth
//
// Se gli InfoNode possono fare publish su welcomeTopic vuol dire che il broker mqtt
//   riconosce id e password forniti a connession time e consente/nega la connessione
//
// I messaggi inviati dagli InfoColumn sul welcomeTopic hanno il seguente formato
//   {"username":"nomeUtenteRiconosciuto", "responseTopic":"nomeTopic"}
//   il producer mqtt può quindi fare una publish sul topic richiesto dall'InfoColumns
//   il formato della risposta sul responseTopic è del tipo 
//   [
//      {
//        "tag":"weather", 
//        "args": {"city":["catania", ...]}
//      }
//    ]
//   => PATTERN REQUEST-REPLY su mqtt
//
// see https://github.com/eclipse/paho.mqtt.golang/blob/master/cmd/simple/main.go
```
#### Feed Producer
La progettazione del componente Feed Producer è stata realizzata secondo le specifiche esposte dal caso d'uso #7 (Scraping RESTful API).

Si suppone una previa corretta configurazione dei parametri richiesti dallo scraper (modificabili nel file docker-compose-dev.yml).

In particolare è stato realizzato il componente atto allo scraping delle informazioni relative al feed Meteo.
Si è scelto di reperire le informazioni necessarie dal sito openweathermap.org, che offre un servizio gratuito e funzionale, previa registrazione.

Il modulo principale del Feed Producer è il modulo main.py, che si occupa della schedulazione delle api request in base ai valori di configurazione definiti nell'environment di docker-compose-dev.yml. In particolare, per lo scraping delle previsioni meteo sono stati scelti i parametri:
 - PRODUCER_WEATHER_APIKEY: api key fornita dal sito openweathermap.org successivamente alla 
    registrazione
 - PRODUCER_WEATHER_CITIES: città della quale andremo a ricavare le previsioni meteo (è prevista la
    sostituzione in futuro con una lista di città per ricavare più previsioni contemporaneamente)
 - PRODUCER_WEATHER_STATES: stato della/delle città interessate (si prevede un ipotetico deploy
   solo nazionale)
 - PRODUCER_WEATHER_TIME: periodo di ripetizione dello scraping, di default è stato scelto il valore
   3600 secondi (una misurazione ogni ora)

È stata definita la funzione get_config_from_env() pe il recupero di questi parametri.

Viene implementato un modulo openweather_api per l'implementazione di scraping e parsing delle informazioni.
In questo modulo è definita una classe OpenWeatherAPI, successivamente importata dal main, per la quale sono a sua volta definiti i metodi:
 - _url: per la costruzione del url per lo scraping del json
 - forecast_hourly: che tramite l'url precedentemente creato esegue una requests.get e ritorna il json da cui successivamente viene ricostruito il dizionario da andare a conservare su redis

Degli Api services forniti da openweathermap.org si è scelto di sfruttare dayly forecast, il quale ci permette di ottenere un json riportante previsioni meteo a blocchi di 3 ore, per 5 giorni complessivi. Per i nostri scopi, si è deciso di limitare la scelta alle prime 3 misurazioni (previsioni per le prossime 9 ore). 
A tal proposito è stato implementato un modulo parse_api da cui è importata un funzione extract_values per l'estrazione di dati da json complessi, utilizzabile anche con gli scraper che verranno implementati in futuro. Tale funzione ritorna delle liste di valori, da cui sono stati estratti i primi 3 elementi al fine di costruire una lista di dizionari (weather_list) di cui fare lo store su redis.

Al fine di poter eseguire uno store scalabile, è stata implementata una classe Repository i cui metodi si adattano a qualsiasi città o tag richiesto. In base ai valori di configurazione, verrà costruita dinamicamente la chiave per redis (di tipo: tag|citta).

## Iterazione 3

### Analisi + Redesign
In questa iterazione si sceglie di lavorare al task #4, si andrà quindi a sviluppare il FeedProvider. Nelle precedenti iterazioni si è evidenziato il fatto che i FeedProducer dovrebbero essere indipendenti dalla specifica tecnologia di storage, nel design precedente FeedProvider e FeedProducer interagiscono con Redis. Al fine di risolvere questa problematica, in questa iterazione si sposterà la competenza della gestione dello storage sul FeedProvider. Avremo, quindi, un FeedProvider capace di accettare richieste HTTP dai FeedProducer che hanno prodotto un dato, questo verrà memorizzato dal FeedProvider che potrà, ricevendo messaggi su MQTT da client, soddisfare le richieste.

Si sceglie di lavorare ai seguenti task:
* MQTT handling
* REST API handling
* Dockerize FeedProducer
* Spostamento competenza storage completamente a carico di FeedProducer


### Progettazione
#### Identity Node
In questa fase si sceglie il linguaggio di programmazione del FeedProducer: Python.
Durante la progettazione del suddetto componente si sceglie di: 
* Utilizzare la libreria FastAPI per la gestione delle richieste HTTP