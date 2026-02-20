Come già accennato nel [README.md](https://github.com/r0bb10/AnimeWorld-Companion), l'idea di base è usare questo Companion come indexer per Sonarr (emulando il protocollo Torznab) e sfruttare Sonarr per gestire nativamente le richieste di download e l'importazione dei file.

Il Companion usa le API per interfacciarsi al portale AnimeWorld e si sincronizza con Sonarr, scambiando informazioni in modo bi‑direzionale. In questo modo AWC può sfruttare le funzionalità native di Sonarr, ad esempio:

- usare i tag per distinguere gli anime dagli altri show;
- impostare se una serie è cercata in versione sub o dub;
- sincronizzare gli anime importandone i metadati necessari;
- monitorare episodi pubblicati o mancanti;
- lasciare a Sonarr l'import dei file (spostamento e rinomina) secondo le regole configurate.

L'obiettivo è creare un'integrazione stretta con Sonarr e sfruttare strumenti come Seerr ([seerr-team/seerr](https://github.com/seerr-team/seerr), prima Overseer / Jellyseerr) per gestire le richieste degli utenti, lasciando a Sonarr il resto del flusso operativo.

Il protocollo Torznab (e la sua variante Newznab per Usenet) fornisce un'interfaccia basata su feed RSS per notificare la disponibilità di contenuti. AWC emula questo protocollo: inizialmente traduceva ciò che AnimeWorld offre in un formato comprensibile da Sonarr per operazioni di ricerca, request e download.

AWC sincronizza i dati dal database di Sonarr e dalle API di AnimeWorld, salvando i metadati nel proprio archivio. Il dettaglio di come vengono usati questi metadati è descritto nella sezione dedicata all'automap.

Quando AWC associa a una stagione un URL di AnimeWorld, è in grado di rispondere alle richieste Torznab di Sonarr e di rendere identificabili gli episodi corretti. In versioni successive è stato introdotto il supporto diretto ai feed RSS di AnimeWorld (endpoint `/rss/episodes`): questi feed vengono scansionati e correlati alle serie mappate in AWC, consentendo notifiche tempestive sui rilasci e il trigger automatico di Sonarr per scan e download.

Sia il recupero dei metadati da AnimeWorld sia il parsing del feed RSS sono implementati con attenzione per non sovraccaricare il portale: AWC effettua caching e limita le richieste dove possibile.

Per il download AWC utilizza la funzionalità nativa di Sonarr nota come "blackhole": AWC deposita i torrent (o i file) nella cartella monitorata da Sonarr, che si occupa di importare, rinominare e spostare il file secondo le proprie impostazioni. AWC verifica lo stato dell'importazione e, se tutto è corretto, marca l'episodio come importato.

È disponibile anche un'opzione di "auto unmonitor" per episodi importati, utile quando si utilizza il monitoraggio "Missing Episodes" in Sonarr.

Il flusso utente tipico è il seguente:

1. L'utente richiede un anime tramite Seerr;
2. Seerr approva la richiesta e chiede a Sonarr di aggiungere la serie (con i tag opportuni);
3. Sonarr importa la serie nel proprio database e invia un webhook ad AWC (evento "On Series Add");
4. AWC, sincronizzato con Sonarr, riceve il refresh e prova l'automap per trovare l'URL corrispondente su AnimeWorld;
5. Se l'automap ha successo, AWC associa la stagione all'URL trovato; altrimenti può riprovare periodicamente (es. ogni 24 ore);
6. All'arrivo di nuovi episodi dal feed RSS di AnimeWorld, Sonarr rileva la disponibilità e, se configurato, avvia il download;
7. AWC gestisce il download nella cartella blackhole (con un download manager interno che supporta limiti di connessioni parallele, pause, resume e retry);
8. Sonarr importa l'episodio scaricato e notifica eventuali servizi esterni (Plex/Emby/Jellyfin);
9. AWC verifica l'importazione, attiva l'eventuale auto unmonitor e il ciclo si conclude.

Tutto questo avviene in modo nativo e trasparente, senza la necessità di database esterni aggiuntivi.

Per dettagli tecnici sull'automap, la sincronizzazione con Sonarr e la configurazione, consultare le altre pagine di questa wiki.
