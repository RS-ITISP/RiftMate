# RiftMate
##  Trova i compagni ideali per la tua squadra

## Descrizione del Progetto
Molti giocatori di League of Legends incontrano difficoltà nel trovare compagni di squadra compatibili per affrontare partite classificate, allenarsi con continuità o semplicemente giocare in compagnia.
RiftMate nasce con l'obiettivo di semplificare questo processo attraverso un sistema di matchmaking che permette ai giocatori di:
- Creare un profilo dettagliato
- Cercare altri giocatori tramite filtri avanzati
- Ricevere suggerimenti automatici
- Valutare il grado di compatibilità
- Comunicare tramite chat privata
- Creare e gestire team
- Partecipare a gruppi di ricerca
La piattaforma si propone di migliorare l'esperienza sociale e competitiva all'interno della community di League of Legends.
---

## Contesto

League of Legends è uno dei videogiochi competitivi online più popolari al mondo.

Nonostante il gioco disponga di un sistema di matchmaking per la creazione delle partite, non offre strumenti efficaci per individuare compagni di squadra compatibili nel lungo periodo.

RiftMate si propone come soluzione di supporto al gioco, consentendo ai giocatori di trovare alleati con caratteristiche simili e costruire relazioni durature.

---

## Target
- Giocatori di League of Legends
- Giocatori Ranked
- Utenti Duo Queue
- Team amatoriali
- Community gaming
- Clan e organizzazioni esport
- Giocatori competitivi
---
# Competitor
## Discord
### Descrizione
Discord è la piattaforma di comunicazione più utilizzata nel settore gaming. Permette la creazione di server e canali vocali e testuali per facilitare la comunicazione tra giocatori.
### Punti di Forza
- Grande diffusione
- Comunicazione vocale avanzata
- Community consolidate
### Debolezze
- Assenza di matchmaking intelligente
- Nessuna compatibilità automatica tra utenti
- Ricerca giocatori limitata
---
## GamerLink
### Descrizione
GamerLink è un'applicazione dedicata alla ricerca e al reclutamento di giocatori per videogiochi online.
### Punti di Forza
- Ricerca rapida di giocatori
- Supporto multi-game
### Debolezze
- Personalizzazione limitata
- Funzionalità meno specifiche per League of Legends
---
# Funzionalità Principali
| Funzionalità | Priorità | Versione |
|-------------|-----------|-----------|
| Registrazione | Alta | MVP |
| Login | Alta | MVP |
| Recupero Password | Alta | MVP |
| Gestione Profilo | Alta | MVP |
| Ricerca Giocatori | Alta | MVP |
| Matchmaking Automatico | Alta | MVP |
| Compatibilità Utenti | Alta | MVP |
| Chat Privata | Alta | MVP |
| Creazione Team | Alta | MVP |
| Reclutamento Membri | Alta | MVP |
| Filtri Avanzati | Media | Versione Premium |
| Statistiche Avanzate | Media | Versione Premium |
| Sistema Segnalazioni | Alta | MVP |
| Dashboard Amministratore | Media | Versione 2 |
---
# Requisiti Funzionali
- Consentire la registrazione di nuovi utenti.
- Consentire l'autenticazione tramite login.
- Permettere il recupero della password.
- Consentire la modifica dell'e-mail associata all'account.
- Consentire la modifica della password dell'utente.
- Consentire l'eliminazione dell'account.
- Permettere la gestione completa del profilo giocatore.
- Consentire la ricerca di giocatori tramite nickname.
- Consentire la ricerca avanzata mediante filtri.
- Suggerire automaticamente profili compatibili.
- Calcolare un grado di compatibilità tra utenti.
- Consentire la gestione delle richieste di matchmaking.
- Consentire l'invio e la ricezione di messaggi privati.
- Consentire agli utenti di bloccare altri utenti.
- Consentire la creazione e la gestione di team.
- Consentire ai capitani di reclutare nuovi membri.
- Consentire agli utenti di candidarsi ai team.
- Inviare notifiche relative a messaggi e suggerimenti.
- Gestire le funzionalità Premium.
- Consentire agli amministratori di moderare la piattaforma.
---
# Requisiti Non Funzionali
I requisiti non funzionali descrivono le caratteristiche qualitative del sistema.
- L'interfaccia deve essere intuitiva e semplice da utilizzare.
- Il sistema deve essere accessibile tramite browser desktop e dispositivi mobili.
- Il tempo medio di risposta delle operazioni di ricerca non deve superare i 2 secondi.
- Le password devono essere archiviate in forma cifrata.
- Le comunicazioni devono avvenire tramite protocollo HTTPS.
- Il sistema deve garantire un'elevata disponibilità del servizio.
- Il sistema deve essere scalabile in funzione dell'aumento degli utenti.
- Il sistema deve rispettare la normativa GDPR per la protezione dei dati personali.
- Il sistema deve essere compatibile con i principali browser moderni.
- Il sistema deve effettuare backup periodici dei dati.
---
# Requisiti di Dominio
I requisiti di dominio derivano dall'ambiente applicativo di League of Legends.
- Ogni giocatore deve poter associare il proprio nickname di League of Legends al profilo.
- Il sistema deve gestire i rank ufficiali di League of Legends.
- Il sistema deve gestire i ruoli di gioco Top, Jungle, Mid, ADC e Support.
- Il sistema deve distinguere i server di gioco supportati da Riot Games.
- La compatibilità tra giocatori deve considerare rank, ruolo e server.
- I suggerimenti devono favorire utenti con obiettivi di gioco compatibili.
- I team devono poter ricercare ruoli mancanti nella propria formazione.
- Il sistema deve consentire la condivisione del Riot ID.
- Il sistema deve supportare la ricerca di compagni per Duo Queue e Flex Queue.
- Il sistema deve essere progettato specificamente per la community di League of Legends.
---
# User Stories

| Chi | Cosa | Perché |
|------|--------|--------|
| Utente | Registrarsi | Utilizzare la piattaforma |
| Utente | Effettuare il login | Accedere al proprio profilo |
| Utente | Recuperare la password dimenticata | Riottenere l'accesso all'account |
| Utente | Modificare la propria e-mail | Mantenere aggiornati i dati dell'account |
| Utente | Cambiare password | Migliorare la sicurezza dell'account |
| Utente | Eliminare il proprio account | Rimuovere definitivamente la propria presenza dalla piattaforma |
| Giocatore | Inserire il proprio nickname LoL | Essere identificato dagli altri utenti |
| Giocatore | Indicare il proprio rank | Mostrare il livello di gioco |
| Giocatore | Indicare il server di appartenenza | Trovare giocatori compatibili |
| Giocatore | Inserire il ruolo principale | Facilitare il matchmaking |
| Giocatore | Inserire un ruolo secondario | Aumentare le possibilità di compatibilità |
| Giocatore | Scrivere una descrizione personale | Presentarsi agli altri utenti |
| Giocatore | Caricare una foto profilo | Personalizzare il proprio profilo |
| Giocatore | Indicare la propria età | Fornire maggiori informazioni agli utenti |
| Giocatore | Specificare la lingua parlata | Comunicare con giocatori compatibili |
| Giocatore | Aggiornare le informazioni del profilo | Mantenere i dati corretti |
| Giocatore | Cercare utenti per nickname | Trovare un giocatore specifico |
| Giocatore | Filtrare per rank | Trovare giocatori dello stesso livello |
| Giocatore | Filtrare per ruolo | Trovare giocatori con ruoli specifici |
| Giocatore | Filtrare per server | Trovare utenti sullo stesso server |
| Giocatore | Filtrare per lingua | Trovare utenti con cui comunicare facilmente |
| Giocatore | Filtrare per fascia oraria | Trovare utenti disponibili negli stessi orari |
| Giocatore | Visualizzare i profili trovati | Valutare possibili compagni di squadra |
| Giocatore | Ordinare i risultati | Individuare più facilmente i profili migliori |
| Giocatore | Salvare i filtri preferiti | Riutilizzarli rapidamente |
| Giocatore | Ricevere suggerimenti personalizzati | Trovare compagni compatibili |
| Giocatore | Ricevere proposte automatiche di compagni | Velocizzare la ricerca di una squadra |
| Giocatore | Visualizzare il grado di compatibilità | Valutare la qualità del match |
| Giocatore | Indicare i propri obiettivi di gioco | Ricevere suggerimenti più pertinenti |
| Giocatore | Ricevere notifiche di compatibilità elevata | Non perdere opportunità interessanti |
| Giocatore | Partecipare a gruppi di ricerca | Cercare compagni in modo collaborativo |
| Giocatore | Rifiutare un suggerimento | Scartare candidati non interessanti |
| Giocatore | Accettare un suggerimento | Avviare una collaborazione |
| Giocatore | Gestire richieste ricevute | Controllare le interazioni ricevute |
| Giocatore | Annullare una richiesta | Interrompere una proposta inviata |
| Giocatore | Consultare la cronologia dei match | Visualizzare le interazioni passate |
| Giocatore | Inviare messaggi privati | Comunicare con altri utenti |
| Giocatore | Ricevere messaggi | Mantenere le conversazioni |
| Giocatore | Visualizzare la cronologia chat | Consultare le conversazioni precedenti |
| Giocatore | Eliminare una conversazione | Gestire le proprie chat |
| Giocatore | Bloccare utenti molesti | Evitare interazioni indesiderate |
| Giocatore | Ricevere notifiche dei messaggi | Rispondere tempestivamente |
| Giocatore | Inviare emoji | Rendere le conversazioni più espressive |
| Giocatore | Condividere il proprio Riot ID | Facilitare l'aggiunta in gioco |
| Capitano | Creare un team | Organizzare una squadra |
| Capitano | Invitare membri | Completare il team |
| Giocatore | Candidarsi a un team | Entrare a far parte di una squadra |
| Capitano | Rimuovere membri | Gestire la composizione del team |
| Team | Definire i giorni di allenamento | Organizzare le attività della squadra |
| Capitano | Cercare ruoli mancanti | Completare la formazione |
| Utente Premium | Usare filtri avanzati | Effettuare ricerche più precise |
| Utente Premium | Comparire più in alto nei risultati | Ottenere maggiore visibilità |
| Utente Premium | Visualizzare statistiche avanzate | Analizzare meglio le proprie attività |
| Utente Premium | Ottenere un badge esclusivo | Distinguersi dagli altri utenti |
| Utente Premium | Ricevere suggerimenti prioritari | Trovare compagni più velocemente |
| Amministratore | Sospendere utenti | Applicare misure disciplinari temporanee |
| Amministratore | Bannare utenti | Rimuovere utenti che violano le regole |
| Amministratore | Gestire segnalazioni | Verificare comportamenti scorretti |
| Amministratore | Visionare statistiche della piattaforma | Monitorare l'andamento del servizio |
| Amministratore | Eliminare contenuti inappropriati | Mantenere l'ambiente sicuro e conforme |
---
# Diagramma dei Casi d'Uso
![Casi d'uso](Cartella/Diagramma_CasiUso.png)
---
# Analisi SWOT

| Strengths  | Weaknesses |
|----------------------------|---------------------------------|
| • Matchmaking intelligente | • Dipendenza dalla community di League of Legends |
| • Specializzazione su League of Legends | • Necessità di raggiungere una massa critica di utenti |
| • Compatibilità basata su più fattori | • Dipendenza dalle API Riot Games |
| • Sistema Team integrato | |
| • Chat dedicata | |

| Opportunities | Threats |
|-----------------------------|-----------------------------|
| • Crescita del settore esport | • Discord |
| • Espansione verso altri giochi competitivi | • GamerLink |
| • Integrazione con piattaforme gaming | • Cambiamenti nelle API Riot Games |
| • Possibile integrazione avanzata con le API Riot Games | • Riduzione dell'interesse verso League of Legends |
# SWOT del Competitor (Discord)

| Strengths  | Weaknesses  |
|----------------------------|-----------------------------|
| • Community enorme | • Assenza di matchmaking basato sulla compatibilità |
| • Comunicazione affidabile | • Ricerca giocatori limitata |
| • Elevata notorietà | • Nessuna valutazione automatica dei profili |
| • Disponibilità multipiattaforma | |

| Opportunities  | Threats  |
|-----------------------------|-----------------------------|
| • Crescita continua del mercato gaming | • Piattaforme verticali specializzate come RiftMate |
| • Nuove integrazioni con videogiochi | • Soluzioni dedicate al recruiting gaming |
| • Espansione dei servizi premium | • Competitor focalizzati sugli esport |

