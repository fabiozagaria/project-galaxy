# Galaxy: design

Data: 2026-12-24. Stato: in attesa di approvazione. Nessun codice scritto.

## Intento e perché

Galaxy gestisce i trasporti interni di un ospedale. Un reparto chiede di spostare un paziente, un campione o del materiale. Il sistema assegna la richiesta a un operatore libero e in turno, l'operatore la prende in carico e la completa, il coordinatore vede la coda e da quanto aspetta ogni richiesta. I dati sono completamente fittizi.

Lo scopo è imparare tecnologie backend attraverso problemi che le richiedono, e saperle spiegare. Il valore del progetto sta nelle decisioni e nelle loro motivazioni, non nel numero di tecnologie usate.

Galaxy prende il posto di MedTransit, progettato a novembre come tre microservizi con Kafka e mai implementato. Ne riusa il dominio e parte delle regole. Le differenze sono spiegate sotto.

## La regola del progetto

**Una tecnologia entra quando si può mostrare il problema che risolve:** un test che fallisce, un dato che si perde, una misura. Fabio l'ha decisa per i microservizi; qui vale per tutto.

## Obiettivi

- Un flusso completo via API: richiesta, assegnazione automatica, presa in carico, completamento.
- Nessuna doppia assegnazione, nemmeno con richieste simultanee. Lo dimostrano test che falliscono se si toglie la protezione.
- Confini tra moduli controllati a ogni build.
- Reparto, operatore e coordinatore con accessi e permessi diversi.
- Notifiche che sopravvivono a un arresto dell'applicazione.
- Misure su dove si accumulano i ritardi, da usare anche per decidere se separare un servizio.
- Un progetto presentabile alla fine di ogni tappa, non solo dell'ultima.

## Non-obiettivi

- Interfaccia grafica: le API si provano da Swagger UI.
- Dati reali, integrazioni con sistemi ospedalieri veri, notifiche vere (email, SMS, push).
- Kubernetes e alta disponibilità.
- Demo online nella tappa 1, che non ha ancora accessi protetti.
- Annullamento, rifiuto e riassegnazione manuale di un trasporto, modifica o chiusura anticipata di un turno. Sono limiti noti, da dichiarare nel README.

## Anti-obiettivi

Il progetto è fallito, anche se funziona, quando contiene:

- una tecnologia senza un problema dimostrabile dietro;
- un modulo che usa le classi interne o le tabelle di un altro;
- una tappa iniziata mentre la precedente è ancora aperta;
- codice che Fabio non sa spiegare.

## Vincoli

- Java 25, Spring Boot 4.2, Spring Modulith 2.2, PostgreSQL 18, Flyway, Maven, Docker Compose, Testcontainers. Verificato il 24 dicembre 2026: Boot 4.2 supporta Java da 17 a 27, Modulith 2.2.0 è costruito su Boot 4.2.0, Flyway è verificato fino a PostgreSQL 18 (la 19 è ancora alla prima release).
- Codice in inglese, documentazione in italiano.
- Il repository è pubblico: nessun segreto e nessun dato reale.
- Il codice parte dopo la prima versione di JobFlow, come era previsto per MedTransit.
- README, AGENTS.md, CLAUDE.md e CONTEXT.md come negli altri repository, aggiornati nella stessa pull request che cambia ciò che descrivono.

## Approcci considerati

| | Approccio | Pro | Contro |
|---|---|---|---|
| **A (scelto)** | Una sola applicazione divisa in moduli. Un servizio si separa solo con una prova che serve | I confini si provano sul codice prima di pagarne il costo. Transazioni locali, un solo processo da avviare | Kafka arriva tardi e i microservizi forse mai |
| B | Microservizi e Kafka da subito, come in MedTransit | Percorso più corto verso Kafka | Confini decisi senza averli provati. Per un solo ospedale è più pesante del problema, come ammetteva il README di MedTransit |
| C | Applicazione a strati classica, senza moduli | La struttura più semplice, partenza veloce | Nessun confine controllato: separare un pezzo più avanti costa di più |

Fabio ha scelto A il 24 dicembre 2026: «microservizi solo se serve».

## Moduli

```text
notification ──► transport ──► staff
```

La freccia indica chi dipende da chi.

| Modulo | Responsabilità | Da quale tappa |
|---|---|---|
| `transport` | Reparti, richieste, coda, assegnazioni, ciclo di vita | 1 |
| `staff` | Operatori e turni. Risponde alla domanda «chi è in turno in questo momento?» | 1 |
| `notification` | Notifiche simulate a reparto e operatore, ricavate dagli eventi di `transport` | 3 |

**Il confine cambia rispetto a MedTransit.** Lì la richiesta stava in un servizio e la sua assegnazione in un altro, e ognuno ascoltava gli eventi dell'altro. Dentro una sola applicazione questo è un ciclo tra moduli, che la verifica di Spring Modulith rifiuta, e lo stato della richiesta esisterebbe in due copie. Richiesta e assegnazione hanno un unico ciclo di vita, quindi stanno nello stesso modulo. I turni restano separati perché in un ospedale vero arriverebbero da un altro sistema.

**Controllo dei confini.** Un test esegue la verifica di Spring Modulith a ogni build: niente cicli, nessun accesso alle classi interne di un altro modulo. Modulith entra subito perché un confine non controllato si rompe senza che nessuno se ne accorga, e controllarlo costa un test. La verifica legge le classi Java, non le query SQL: che ogni modulo usi solo le proprie tabelle si controlla in review.

## Regole di dominio

```text
WAITING ──► ASSIGNED ──► IN_PROGRESS ──► COMPLETED
   ▲            │
   └────────────┘
   operatore non più in turno, trasporto non iniziato
```

1. Una richiesta contiene reparto, tipo (paziente, campione, materiale), priorità (urgente o ordinaria), partenza, destinazione e una nota facoltativa. Non contiene dati del paziente, nemmeno inventati: per un paziente la partenza indica stanza e letto.
2. La coda è ordinata per priorità e, a parità, per ordine di arrivo. Un'urgenza scavalca la coda, ma non toglie un operatore già assegnato.
3. Una richiesta va a un operatore in turno e senza trasporti aperti. Se ce n'è più di uno, va a quello libero da più tempo: si conta dall'ultimo trasporto completato o, se nel turno non ne ha ancora fatti, dall'inizio del turno. Ogni operatore può fare ogni tipo di trasporto.
4. Una richiesta ha al massimo un operatore. Un operatore ha al massimo un trasporto aperto, cioè assegnato o in corso.
5. Solo l'operatore assegnato può prendere in carico e completare.
6. Se l'operatore assegnato non è più in turno e non ha iniziato, il trasporto torna in coda con priorità e ordine di arrivo originali. Un trasporto già iniziato si porta a termine anche oltre il turno.
7. Un turno comprende l'istante di inizio, esclude quello di fine e può attraversare la mezzanotte. I turni dello stesso operatore non si sovrappongono.
8. Per ogni richiesta si può ricostruire chi l'ha avuta e quando, comprese le assegnazioni tornate in coda.

**Quando parte l'assegnazione.** In tre momenti: quando arriva una richiesta, quando un operatore completa un trasporto, e a intervalli regolari. Il controllo periodico copre inizio e fine dei turni e recupera i tentativi falliti. L'operazione è sempre la stessa e ripeterla non produce effetti doppi.

**Creazione e assegnazione sono separate.** Se l'assegnazione fallisce, la richiesta è comunque salvata e resta in coda. La risposta alla creazione può quindi mostrare ancora `WAITING`: lo stato aggiornato si legge con una `GET`.

**Il tempo** viene da un `Clock` iniettabile, così i test non dipendono dall'ora di sistema.

## Tappa 1: il flusso principale

Il primo piano di implementazione copre solo questa tappa.

### API

| Chi | Endpoint | Cosa fa |
|---|---|---|
| Reparto | `POST /api/transports` | Crea una richiesta |
| Reparto | `GET /api/transports/{id}` | Mostra stato e operatore |
| Operatore | `GET /api/transports/current` | Mostra il suo trasporto aperto |
| Operatore | `POST /api/transports/{id}/start` | Prende in carico |
| Operatore | `POST /api/transports/{id}/complete` | Completa |
| Coordinatore | `GET /api/transports?status={stato}` | Elenca i trasporti in uno stato, con il tempo trascorso dalla richiesta. Con `WAITING` è la coda, in ordine |
| Coordinatore | `POST /api/operators`, `POST /api/shifts` | Crea operatori e turni |

I reparti sono dati di esempio caricati all'avvio, con codici leggibili indicati nel README.

Nella tappa 1 non c'è autenticazione: le tre chiamate dell'operatore ricevono un parametro `operatorId` e la regola 5 vale per l'operatore dichiarato. Chiunque può quindi dichiararsi qualcun altro. È il problema da cui parte la tappa 2, dove l'operatore si ricava dal token e il parametro sparisce.

Errori in formato `application/problem+json` (RFC 9457): `400` per dati non validi, `403` se l'operatore dichiarato non è quello assegnato, `404` per una risorsa che non esiste, `409` per un'operazione non ammessa nello stato attuale.

### Concorrenza

Un nuovo arrivo, un completamento e il controllo periodico possono assegnare nello stesso momento. I rischi sono due:

- **Due richieste, un operatore.** Entrambe lo vedono libero ed entrambe lo prendono.
- **Una richiesta, due operatori.** Due tentativi scelgono la stessa richiesta e la danno a persone diverse. Il secondo può sovrascrivere il primo senza alcun errore.

Servono due protezioni, ciascuna valida per entrambi i casi:

- **Un vincolo nel database**, che impedisce la doppia assegnazione anche se il codice sbaglia.
- **Un meccanismo nel codice**, che evita di arrivare a quel punto. Lo sceglie Fabio tra lock pessimistico, versionamento ottimistico e assegnazioni eseguite una alla volta. Il piano li confronta.

La soluzione deve reggere con due istanze dell'applicazione: un blocco nella memoria di un solo processo non basta.

### Chiusa quando

- [ ] Da un ambiente pulito, un comando avvia database e applicazione e il flusso completo funziona via API.
- [ ] Con molte richieste simultanee e un solo operatore libero, l'assegnazione è una sola e le altre richieste restano in coda, senza errori per chi le ha create.
- [ ] Con una sola richiesta in coda, molti operatori liberi e più tentativi simultanei, l'operatore assegnato è uno solo.
- [ ] Il vincolo nel database e il meccanismo nel codice hanno ciascuno un test, che fallisce se quella protezione si toglie.
- [ ] Se la presa in carico e il ritorno in coda avvengono nello stesso momento, ne riesce una sola.
- [ ] Un'urgenza arrivata dopo viene assegnata prima di una richiesta ordinaria ancora in coda.
- [ ] I test sui dati girano su PostgreSQL vero, con Testcontainers.
- [ ] La verifica dei moduli e tutti i test girano a ogni pull request con GitHub Actions.
- [ ] Il README spiega le decisioni prese, compreso il meccanismo di concorrenza, e dichiara i limiti.
- [ ] Fabio spiega a voce il flusso e la concorrenza senza guardare il codice.
- [ ] La versione è marcata con il tag `v0.1.0`.

## Tappe successive

Ognuna comincia con un suo design breve, approvato prima del codice.

| Tappa | Problema da mostrare prima | Cosa entra | Chiusa quando |
|---|---|---|---|
| 2. Accessi | Chiunque può completare il trasporto di un altro | Keycloak, Spring Security come OAuth2 Resource Server, ruoli e proprietà delle risorse | Token assente o non valido: `401`. Permesso mancante o risorsa altrui: `403`. Almeno un test usa un token emesso da Keycloak |
| 3. Notifiche | Se l'applicazione si ferma subito dopo il salvataggio, la notifica si perde | Modulo `notification`, eventi, registro degli eventi di Spring Modulith, idempotenza | Un test interrompe l'elaborazione a metà. Alla ripartenza la notifica compare, una volta sola |
| 4. Misure | Non si sa dove nascono i ritardi | Metriche, tracing, dashboard, test di carico | Attesa per priorità, lunghezza della coda e tempi di risposta misurati sotto carico. Decisione scritta sulla separazione dei servizi |
| 5. Sistema esterno | Un altro programma deve conoscere lo stato dei trasporti, anche se era spento quando è cambiato | Kafka, contratti degli eventi con versione, dead-letter topic, consumatore idempotente | Il consumatore si ferma, riparte e recupera. Un messaggio non valido va in dead-letter senza bloccare gli altri |

**Perché Kafka è l'ultima.** Dentro una sola applicazione le notifiche sono già al sicuro grazie al registro degli eventi, salvato in PostgreSQL nella stessa transazione del dato. Kafka serve quando chi ascolta è un altro programma, con i suoi tempi e i suoi guasti. Nella tappa 5 quel programma è simulato, per esempio un tabellone di reparto. È un sistema esterno, non un microservizio ricavato da Galaxy.

## Quando separare un servizio

Non è una tappa. Si decide alla fine della tappa 4 e serve almeno una di queste prove:

- un modulo ha bisogno di molte più risorse degli altri, misurato sotto carico;
- il guasto o la lentezza di un modulo blocca gli altri e non si risolve dentro l'applicazione;
- un modulo deve essere rilasciato con tempi diversi dagli altri.

Se nessuna è vera si scrive «non serve», con i numeri. È un risultato valido quanto una separazione. Il primo candidato è `notification`, perché nessun altro modulo dipende da lui.

Ipotesi da confermare con Fabio: un ospedale genera centinaia di richieste al giorno, non al secondo. Se è così, la risposta attesa è «non serve».

## Come si lavora

- Fabio scrive il codice di dominio e ogni tecnologia la prima volta che compare. L'assistente prepara specifica e piano, scrive le parti ripetitive (configurazione, Docker Compose, dati di esempio, struttura dei test) e fa review.
- Una tappa alla volta, in pull request piccole. Il merge lo decide Fabio.
- Ogni decisione importante lascia una nota breve nel repository: contesto, alternative, scelta, conseguenze.

## Deciso da Fabio

- Un backend Java e Spring Boot, sviluppato con il supporto dell'AI, per imparare tecnologie nuove.
- MedTransit viene eliminato.
- Microservizi solo se serve.

## Proposte da verificare

Le prime sei riguardano il lavoro reale in reparto, che Fabio conosce meglio.

1. Due soli livelli di priorità, e un'urgenza non toglie un operatore già assegnato.
2. Un solo operatore per trasporto, e ogni operatore può fare ogni tipo di trasporto.
3. Tra più operatori liberi, il trasporto va a chi è libero da più tempo.
4. Un trasporto assegnato e non iniziato torna in coda quando l'operatore non è più in turno.
5. Nessun tempo massimo per la presa in carico.
6. La richiesta non contiene dati del paziente.
7. Il dominio resta quello dei trasporti ospedalieri.
8. Il codice parte dopo la prima versione di JobFlow.
9. La divisione del lavoro descritta in «Come si lavora», e la spiegazione a voce come condizione per chiudere la tappa 1.
10. Keycloak alla tappa 2. Fabio lo aveva chiesto per MedTransit il 7 dicembre 2026.
11. Kafka alla tappa 5, per un sistema esterno simulato.
12. Richiesta e assegnazione nello stesso modulo, turni in un altro.
13. Codice in inglese, Maven, GitHub Actions dalla prima pull request con codice.

## Lasciato a chi sviluppa

- Modello dati, nomi delle classi e package di base.
- Meccanismo di concorrenza, tra quelli indicati nella tappa 1.
- Intervallo del controllo periodico.
- Assegnazione sincrona o asincrona dopo una creazione o un completamento.
- Chiavi esterne tra tabelle di moduli diversi: sì o no, con la motivazione.
- Come garantire che i turni dello stesso operatore non si sovrappongano.
- Librerie per Swagger UI, dashboard e test di carico, da scegliere sulle versioni del momento.

## Limiti noti

- Se un operatore in turno non prende in carico, il trasporto resta fermo fino a fine turno: nessun tempo massimo lo rimette in coda. Il coordinatore lo vede nell'elenco ma non può intervenire.
- Se le urgenze arrivano senza sosta, le richieste ordinarie possono aspettare a lungo. La tappa 4 misura l'attesa per priorità e dice se è un problema reale.
- La scelta dell'operatore non considera dove si trova.
- Tra la fine di un turno e il controllo periodico successivo, un trasporto non iniziato resta assegnato all'operatore uscente, che può ancora prenderlo in carico.
- La nota è testo libero: nulla impedisce di scriverci i dati di un paziente. Con dati fittizi si accetta, ma il README deve dirlo.
