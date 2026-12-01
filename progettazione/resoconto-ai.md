# Resoconto del lavoro con l’AI

## Sessione 1

- Ho utilizzato ChatGPT per completare i file `eventi.json` e `sedi.json`, recuperando le informazioni dalle pagine HTML già realizzate e mantenendo la struttura dei dati forniti.
- Ho chiesto di realizzare una scheda dati nel file `SCHEMA.md`, descrivendo le entità, i campi, le chiavi primarie e la relazione tra Evento e Sede, rappresentata attraverso uno schema Mermaid.
- Ho utilizzato l’AI per rendere dinamica la pagina Programma attraverso `fetch()`, sostituendo le schede statiche con schede generate automaticamente dai file JSON.
- Ho scartato la proposta iniziale di creare un file JavaScript separato, preferendo inserire il codice direttamente in `programma.html`, senza aggiungere file non richiesti dalla consegna.
- Ho verificato il funzionamento delle schede attraverso Live Preview. Aprendo direttamente il file HTML nel browser, ho riscontrato un errore di caricamento dei dati dovuto alle restrizioni di sicurezza relative all’utilizzo di `fetch()` con file locali. Il problema è stato risolto utilizzando un server locale.
- Ho chiesto di integrare l’API Open-Meteo nella pagina `info.html`, mostrando temperatura, velocità del vento, ora del dato e fonte delle informazioni, prevedendo anche la gestione degli errori.
- Durante le modifiche ho richiesto di mantenere lo stile grafico originale del sito, riutilizzando le classi CSS esistenti.
- Rimangono da completare la verifica finale dei dati, il controllo del meteo e la verifica del funzionamento del sito pubblicato su GitHub Pages.
## Sessione 2

- Ho chiesto a ChatGPT di convertire i dati degli eventi e delle sedi da JSON a CSV, mantenendo i campi e la relazione tra le due entità.
- Ho creato le schede `eventi` e `sedi` in Google Fogli e le ho pubblicate sul web.
- Ho chiesto di modificare `programma.html` per leggere i CSV pubblicati attraverso `fetch()` e Papa Parse, mantenendo lo stile delle schede e la gestione degli errori.
- Quando gli appuntamenti non comparivano, ho chiesto di individuare il problema: gli indirizzi utilizzavano `pubhtml` invece di `pub` con il parametro `output=csv`. Ho ricevuto il codice corretto.
- Ho chiesto indicazioni per creare la scheda `notizie` in Google Fogli e importare le ultime cinque notizie dal feed RSS di ANSA Piemonte attraverso `IMPORTFEED` e `CHOOSECOLS`.
- Ho richiesto il codice per aggiungere alla Home la sezione «Notizie da Torino», con date in italiano, titoli collegati agli articoli originali, indicazione della fonte e gestione degli errori.
- Ho chiesto di mantenere lo stile grafico del sito, aggiungendo soltanto le regole CSS necessarie alla nuova sezione.
- Ho chiesto chiarimenti sullo script facoltativo di aggiornamento orario del feed, comprendendo che il parametro `?v=` viene aggiunto automaticamente dallo script e non manualmente.
- Ho chiesto di aggiornare `dati/SCHEMA.md` per documentare le tre schede pubblicate, i relativi indirizzi CSV e la nuova modalità di aggiornamento dei dati direttamente da Google Fogli, senza commit su GitHub.
- Rimane da verificare il corretto caricamento dei CSV, la visualizzazione delle notizie e il funzionamento complessivo del sito pubblicato su GitHub Pages.
