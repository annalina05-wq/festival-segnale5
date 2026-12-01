# Scheda dati 

## 1. Entità

- **Evento** (scheda `eventi` di Google Fogli): rappresenta un appuntamento del festival.
- **Sede** (scheda `sedi` di Google Fogli): rappresenta un luogo in cui si svolgono gli eventi.

## 2. Campi delle entità

### Evento

| Campo | Tipo | Esempio |
|---|---|---|
| `id` | Stringa (identificativo numerico) | `1` |
| `titolo` | Stringa | Lettere in movimento |
| `data` | Stringa (YYYY-MM-DD) | 2026-06-12 |
| `orario` | Stringa (HH:MM) | 10:00 |
| `categoria` | Stringa | Incontro |
| `descrizione` | Stringa | Come cambia un messaggio quando cambiano le lettere? Un incontro su tipografia, ritmo e comunicazione visiva. |
| `immagine` | Stringa | assets/lettere-in-movimento.svg |
| `immagine_alt` | Stringa | Lettere geometriche disposte su una griglia |
| `sede_id` | Stringa (identificativo numerico) | `1` |

### Sede

| Campo | Tipo | Esempio |
|---|---|---|
| `id` | Stringa (identificativo numerico) | `1` |
| `nome` | Stringa | Officina Nord — Sede centrale |
| `indirizzo` | Stringa | Corso Duca degli Abruzzi 24, Torino |

## 3. Chiavi primarie

La chiave primaria di entrambe le entità è `id`: un identificativo numerico, univoco all'interno della propria entità e stabile nel tempo. Nel CSV gli identificativi vengono letti come stringhe.

## 4. Relazione

Una sede può ospitare più eventi, mentre ogni evento si svolge in una sola sede. La relazione è uno-a-molti (1:N).

`Evento.sede_id` è la chiave esterna che fa riferimento a `Sede.id`. Nome e indirizzo della sede sono memorizzati soltanto nella scheda `sedi` di Google Fogli.

## 5. Quantità

- 6 eventi
- 3 sedi

## 6. Aggiornamento dei dati

Chi gestisce il sito aggiorna eventi e sedi direttamente nelle rispettive schede di Google Fogli, pubblicate sul web in formato CSV. Le modifiche ai dati non richiedono commit su GitHub. La pagina legge gli indirizzi CSV pubblicati e mostra i dati aggiornati quando Google rende disponibile la nuova versione. I file JSON possono restare nella cartella `dati/` come copia, ma non vengono più letti dalla pagina Programma.

## 7. Visualizzazione nella pagina

La pagina Programma mostra i sei appuntamenti del festival con titolo, data, orario, categoria, descrizione, immagine e sede associata. La pagina legge i due CSV pubblicati tramite Papa Parse e associa `sede_id` a `id` per recuperare il nome della sede senza duplicarlo nei dati degli eventi. Se la sede non viene trovata, mostra «Sede da definire». Il testo alternativo descrive l'immagine per l'accessibilità.

## Schema Evento–Sede

```mermaid
erDiagram
    SEDE ||--o{ EVENTO : ospita
    SEDE {
        int id PK
        string nome
        string indirizzo
    }
    EVENTO {
        int id PK
        string titolo
        string data
        string orario
        string categoria
        string descrizione
        string immagine
        string immagine_alt
        int sede_id FK
    }
```

## 8. Notizie

La scheda `notizie` di Google Fogli contiene i campi `titolo`, `link` e `data`, letti come stringhe nel CSV. I dati provengono dal feed RSS di ANSA Piemonte tramite `IMPORTFEED` e vengono aggiornati da Google a intervalli. La Home legge il CSV pubblicato e mostra al massimo cinque notizie con data in italiano, titolo collegato all’articolo originale e indicazione della fonte. In caso di errore mostra un messaggio senza bloccare il resto della pagina.

## 9. Indirizzi CSV pubblicati

- Eventi: https://docs.google.com/spreadsheets/d/e/2PACX-1vTLzhsZaREKdpkIJz233m9OGc0pkibxYVDwZC5Lh4VvRwT1pvZhfpFvhZpZHY42TjBtiw2pxYAbP_VY/pub?gid=1017420939&single=true&output=csv
- Sedi: https://docs.google.com/spreadsheets/d/e/2PACX-1vTLzhsZaREKdpkIJz233m9OGc0pkibxYVDwZC5Lh4VvRwT1pvZhfpFvhZpZHY42TjBtiw2pxYAbP_VY/pub?gid=1402442086&single=true&output=csv
- Notizie: https://docs.google.com/spreadsheets/d/e/2PACX-1vTLzhsZaREKdpkIJz233m9OGc0pkibxYVDwZC5Lh4VvRwT1pvZhfpFvhZpZHY42TjBtiw2pxYAbP_VY/pub?gid=97200612&single=true&output=csv

Il diagramma Evento–Sede rappresenta i tipi logici degli identificativi; nel CSV tutti i valori sono testo.
