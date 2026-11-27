# GameTables — Specifica UX/UI v0.1

## Riferimento visivo approvato

![Master](../design-reference/00-master-reference.png)

Riprodurre con elevata fedeltà il linguaggio visivo del master: tema chiaro, bianco e verde dominanti, accenti pastello leggibili, card morbide, ombre diffuse, aloni discreti, tavoli con profondità e avatar, illustrazioni ludiche. Non usare il mockup come sfondo statico: implementare componenti responsive e accessibili. I contenuti di esempio non sono dati reali. Il layout non è vincolato pixel per pixel, ma non va semplificato in una dashboard gestionale generica.

Stack: Angular standalone, Ionic Angular, TypeScript, Signals + RxJS, Reactive Forms, SCSS/CSS variables, Ionicons, Angular Router e Service Worker. Mobile-first; desktop con navigazione laterale e griglia adattiva. Animazioni 150–250 ms, rispetto di prefers-reduced-motion. Obiettivo WCAG 2.2 AA, tap target 44×44 px, focus visibile e stati non comunicati solo dal colore. Italiano iniziale, predisposizione i18n.

## Navigazione

Tab mobile: Eventi (principale), Storico, Profilo; Gruppi quando attivata la UX multigruppo. Centro notifiche tramite campanella con contatore; accesso amministrativo tramite ingranaggio in un angolo dell'header, visibile solo ai ruoli autorizzati. Le schermate Evento danno centralità ai tavoli. Il mockup master non vincola le etichette della navigazione.

## Schermate

| ID | Schermata | Contenuto / azioni | Fase |
|---|---|---|---|
| S01 | Login | Branding, accesso Google, errori e privacy | MVP |
| S02 | Eventi | Prossimo evento in evidenza, eventi futuri, apertura dettaglio | MVP |
| S03 | Dettaglio evento | Data, luogo, contatori, tavoli visuali, proponi gioco, partecipa/lascia/cambia | MVP |
| S04 | Crea tavolo | Gioco manuale/BGG se attivo, copertina, espansioni distinte, min/max, durata, regolamento, note, occupa posto | MVP |
| S05 | Modifica tavolo | Form precompilato, validazione capienza, annullamento | MVP |
| S06 | Cambio tavolo | Conferma con tavolo attuale e destinazione | MVP |
| S07 | Elenco gruppi | Ricerca, schede e stato appartenenza | Evoluzione |
| S08 | Dettaglio gruppo | Descrizione, logo, eventi, richiesta adesione; non mostrare amministratori | Evoluzione |
| S09 | Richiesta adesione | Conferma, messaggio facoltativo, esito | Evoluzione |
| S10 | Invito | Login, validazione, accettazione e navigazione al gruppo | Evoluzione |
| S11 | Notifiche | Elenco, non lette, segna come lette, deep link | MVP |
| S12 | Profilo | Avatar, nome, email propria, preferenze, logout | MVP |
| S13 | Preferenze | Push e categorie di notifica | MVP |
| S14 | Storico | Eventi conclusi/annullati, filtri | MVP |
| S15 | Dettaglio storico | Riutilizza S03 in sola lettura | MVP |
| S16 | Admin gruppo | Hub amministrativo tramite ingranaggio | MVP |
| S17 | Membri | Ruoli, blocco, riabilitazione | MVP |
| S18 | Richieste | Approva/rifiuta | Evoluzione |
| S19 | Inviti | Genera, copia, revoca, scadenza, utilizzi | Evoluzione |
| S20 | Admin eventi | Crea, modifica, chiudi, annulla, eventuale riapertura | MVP |
| S21 | Form evento | Titolo, data, ora, luogo, descrizione | MVP |
| S22 | Luoghi | Anagrafica e modifica | MVP |

## Regole delle interazioni

- Una sola iscrizione a tavolo attivo per utente per evento; partecipazione implicita solo se seduto. Nessun RSVP separato.
- Creazione di più tavoli consentita; occupazione di default, con possibilità di rinunciare. Se già seduto, chiedere conferma esplicita prima di trasferire l'iscrizione; mantenere la precedente se il trasferimento fallisce.
- Sedute puramente figurative: tap su posto libero o pulsante Partecipa equivalenti, nessun ordine persistito. Avatar e nome per membri attivi; utenti esterni vedono solo occupazione anonima.
- Tavolo annullato resta visibile, non prenotabile; le iscrizioni attive vengono liberate. Capienza massima mai inferiore agli iscritti attuali. Conservare storico.
- Stati tavolo: in formazione, giocabile, completo, annullato. Stato evento aperto fino a chiusura amministrativa, anche dopo l'inizio.
- Configurazione espansioni come lista; capacità suggerita non additiva e modificabile dal proponente. Dati originali BGG separati dalle impostazioni del tavolo.
- Tutte le azioni devono gestire loading, errore, successo, stato vuoto e conflitti di concorrenza; nessun successo mostrato prima della conferma backend.

## Componenti condivisi

`app-event-card`, `app-table-card`, `app-seat-map`, `app-player-avatar`, `app-status-badge`, `app-game-cover`, `app-group-card`, `app-notification-item`, `app-empty-state`, `app-confirm-dialog`.

## Mockup da produrre

Priorità: Login, Eventi, Dettaglio evento (master già approvato), Crea tavolo, Notifiche, Profilo; poi Storico, Cambio tavolo, Admin e schermate multigruppo. Non considerare approvati i mockup non ancora realizzati.

## Decisioni da consolidare

Palette e token tipografici definitivi, breakpoint desktop, dettagli dei form amministrativi, comportamento di riapertura evento e visibilità storica precisa. Le funzionalità multigruppo sono previste nel modello dati fin dall'MVP, ma le UI di esplorazione, richieste e inviti sono pianificate per la fase successiva; verificare se anticiparle per GobCon.
