# Lagrange: design

Data: 24 dicembre 2026. Fabio ha approvato l'idea. Questo testo la mette per iscritto, da rileggere prima di scrivere codice. Descrive l'insieme e definisce nel dettaglio la tappa 1.

## Che cos'è

Lagrange è un sistema immunitario per computer Linux, scritto in Java. Ha quattro pezzi.

1. **La trappola** è un finto server Linux messo su internet per farsi attaccare. Registra che cosa fanno gli intrusi e cattura i virus che portano.
2. **Il laboratorio** fa partire quei virus dentro un computer finto e racconta che cosa fanno.
3. **Il vaccino** è una regola firmata che serve a riconoscere un virus.
4. **I guardiani** girano sui computer Linux da proteggere. Ricevono i vaccini e bloccano quei virus prima che partano.

```mermaid
flowchart TD
    intruso["Intruso"] -->|attacca| sentinella["Sentinella<br/>finto server Linux"]
    sentinella -->|visite e file catturati| centrale["Centrale<br/>archivio, pannello, avvisi"]
    centrale -->|file sospetto| laboratorio["Laboratorio<br/>computer finto"]
    laboratorio -->|che cosa ha fatto| centrale
    centrale -->|vaccino da approvare| fabio["Fabio<br/>approva e firma"]
    fabio -->|vaccino firmato| guardiani["Guardiani<br/>computer protetti"]
```

Il nome è quello di Joseph-Louis Lagrange, matematico e astronomo nato a Torino. In due dei punti dello spazio che portano il suo nome, il Sole e Giove tengono intrappolati migliaia di asteroidi, i Troiani.

## Perché

Fabio vuole un progetto lungo e serio per approfondire Java, Spring Boot, sicurezza, crittografia e sistemi operativi, da far crescere e mantenere per anni. Non verrà venduto. Conta costruire il ciclo intero e saperlo spiegare.

L'idea non è nuova. IBM descrisse un sistema immunitario per computer [nel 1997](https://research.ibm.com/publications/immune-system-for-cyberspace). Esistono già [Cowrie](https://github.com/cowrie/cowrie), una trappola scritta in Python, e [fapolicyd](https://github.com/linux-application-whitelisting/fapolicyd), che decide quali programmi possono partire su Linux.

## Quando il progetto è fallito, anche se funziona

- Contiene codice che Fabio non sa spiegare.
- Qualcuno usa la trappola per attaccare altri.
- Un virus catturato gira sul processore vero o finisce nel repository.
- Un guardiano blocca il computer che doveva proteggere.

## Che cosa non farà

- Contrattaccare, o entrare nei computer degli intrusi.
- Sostituire un antivirus vero.
- Proteggere Windows. Lì per bloccare un programma serve [un driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/load-order-groups-and-altitudes-for-minifilter-drivers), che in Java non si scrive.
- Usare Kubernetes o l'alta disponibilità, che qui non risolvono nessun problema.

## Approcci considerati

**Che cosa costruire**

| Approccio | A favore | Contro |
|---|---|---|
| Solo la trappola | È il pezzo più piccolo | Si osserva e basta. Fabio voleva qualcosa di più |
| Solo l'antivirus | Protegge subito un computer | Servono elenchi di virus fatti da altri |
| **Il ciclo intero (scelto)** | La trappola procura i virus, il laboratorio li studia, i guardiani usano il risultato | È molto più lungo, quindi ogni parte deve reggersi da sola |

**Dove far partire i virus**

| Approccio | A favore | Contro |
|---|---|---|
| Una macchina virtuale usa e getta | Ci gira quasi tutto | Il virus gira davvero: un errore di isolamento è un incidente. E si scrive poco Java |
| Da nessuna parte: si legge solo il file | Nessun rischio | Quello che il virus nasconde resta nascosto |
| **Un computer finto in Java (scelto)** | Il virus non tocca mai il processore vero, e si impara come funzionano processore e sistema operativo | È lungo da scrivere, e alcuni virus non ci gireranno |

**Quanti programmi**

| Approccio | A favore | Contro |
|---|---|---|
| Uno solo | È il più semplice | Chi si fa attaccare starebbe insieme al database e alle chiavi |
| **Pochi, separati per sicurezza (scelto)** | Se cade la sentinella, database e chiavi stanno altrove | Vanno fatti parlare tra loro |
| Molti microservizi | Nessuno, qui | Complicazione senza un problema da risolvere |

## I programmi

| Programma | Che cosa fa | Perché sta da solo | Dalla tappa |
|---|---|---|---|
| Sentinella (`sentinel`) | È il finto server SSH, l'unico pezzo esposto | È fatta per essere attaccata: non conosce né il database né le chiavi | 1 |
| Centrale (`hub`) | Salva tutto in PostgreSQL, sigilla le registrazioni, manda gli avvisi | Non è raggiungibile da internet | 2 |
| Pannello (`panel`) | È la pagina Angular da cui si guarda tutto | Gira nel browser | 4 |
| Laboratorio (`lab`) | Esegue i virus nel computer finto | Lavora su file ostili: niente rete, niente chiavi, tempo e memoria limitati | 9 |
| Guardiano (`guardian`) | Blocca i programmi su un computer Linux | Gira su altri computer, come amministratore | 12 |

Sentinella, centrale e laboratorio sono applicazioni Spring Boot. Il guardiano è Java senza Spring, perché gira come amministratore e deve restare piccolo. Anche il processore finto è una libreria senza Spring. Il repository è uno solo, con un modulo Maven per programma e il pannello a parte.

**Come si parlano**

- **Dalla sentinella alla centrale:** HTTP, con un token che permette solo di aggiungere, mai di leggere. La sentinella scrive prima sul proprio diario e poi manda, così se la centrale è spenta non si perde niente. Ogni evento ha un identificativo: riceverlo due volte non crea doppioni. Nella tappa 6 il token lascia il posto ai certificati.
- **Dalla centrale al laboratorio:** RabbitMQ, dalla tappa 11. Un'analisi è lunga, può fallire e va ripetuta.
- **Verso il guardiano:** è lui a chiedere se c'è un vaccino nuovo, così il computer protetto non apre nessuna porta. Si fida solo della firma, non di chi gli consegna il file. Da dove lo prende si decide nel design della parte 3, perché la centrale da internet non si raggiunge.

## Come funziona dentro

- **La trappola parla SSH.** Apache MINA SSHD gestisce il protocollo: cifratura, chiavi e connessioni. Quando qualcuno prova una password chiama il nostro codice, che risponde sì o no. Dalla tappa 5 ogni comando dell'intruso è solo testo: si legge, si applica a un file system finto in memoria e si risponde con altro testo.
- **Il computer finto è un interprete.** Un programma è una lista di istruzioni numeriche. Un ciclo Java ne legge una alla volta e la imita. I registri del processore sono un array di `int`, la memoria è fatta di array di byte. Quando il virus chiede qualcosa al sistema, per esempio di aprire un file, gli risponde il nostro Linux finto, che se lo segna.
- **Il vaccino è un file firmato.** Contiene l'impronta SHA-256 del virus e, dalla tappa 14, quello che serve a riconoscere le copie modificate. La firma è ML-DSA.
- **Il guardiano è un portiere.** Prima di avviare un programma, Linux può chiedere il permesso a un altro, con una funzione che si chiama [fanotify](https://www.man7.org/linux/man-pages/man7/fanotify.7.html). A rispondere sì o no è il nostro Java, che chiama il sistema con la Foreign Function & Memory API.

## Come è organizzato il codice

L'architettura di riferimento è quella esagonale. Le regole del progetto stanno al centro e non sanno chi c'è fuori. SSH, HTTP, database e RabbitMQ si collegano attraverso interfacce, le porte, e ogni porta ha la sua implementazione, l'adattatore. Così si può cambiare database, o aggiungere una trappola, senza toccare le regole.

Entra dove serve, non tutta subito:

| Tappa | Dove | Che cosa si fa |
|---|---|---|
| 1 | Sentinella | Poche classi, senza strati: sarebbero più cartelle che codice. Vale un confine solo: la logica non conosce né Spring né SSH |
| 2 | Centrale | Nasce esagonale, perché qui arrivano insieme regole vere, un database e un'API |
| 9 | Laboratorio | Il processore è il centro, e il Linux finto gli si collega attraverso una porta |

I confini li controlla un test con [ArchUnit](https://www.archunit.org), a ogni build. Altri schemi, come CQRS, entrano solo davanti a un problema che risolvono.

## Le parole del progetto

| Parola | Nel codice | Significato |
|---|---|---|
| Tentativo | `Attempt` | Una password provata |
| Visita | `Visit` | Tutto quello che succede tra l'ingresso e l'uscita di un intruso |
| Evento | `Event` | Una riga della registrazione. Si aggiunge, non si modifica |
| Campione | `Sample` | Un file catturato, riconosciuto dalla sua impronta SHA-256 |
| Referto | `Report` | Quello che il laboratorio ha visto fare a un campione |
| Vaccino | `Vaccine` | Una regola firmata che riconosce un campione e, dalla tappa 14, le sue copie modificate |

## Regole che non si toccano

1. Niente di ciò che arriva da fuori viene eseguito sul computer vero. Un test lo controlla a ogni build.
2. La trappola non fa da ponte verso altri: niente tunnel, e niente traffico in uscita salvo i download controllati della tappa 7.
3. Non si contrattacca.
4. Tutto ciò che arriva da fuori ha un limite di tempo, memoria, dimensione e numero.
5. Il testo scritto da un intruso non finisce mai grezzo in un log, in una query o in una pagina.
6. Il server su internet serve solo a questo progetto: niente di personale e nessun altro servizio.
7. I virus catturati stanno cifrati, fuori dal repository, e si aprono solo nel laboratorio. Mai in QEMU, che passerebbe le loro richieste al sistema vero: lì girano solo programmi innocui scritti per le prove.
8. La chiave che firma i vaccini non sta mai su un computer raggiungibile da internet.
9. Se il guardiano si rompe, il computer continua a funzionare. Il guardiano risponde entro un tempo massimo, e un controllo esterno lo chiude se non lo fa. Finché non supera queste prove gira solo su macchine virtuali.
10. Un vaccino nuovo prima osserva, poi blocca. Nel luglio 2024 [un aggiornamento difettoso di CrowdStrike](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/) mandò in crash [circa 8,5 milioni di computer Windows](https://www.techtarget.com/cybersecurity/news/366596532/Microsoft-Faulty-CrowdStrike-update-affected-85M-devices).
11. Restano fuori dal repository pubblico i segreti, le password catturate, gli indirizzi IP e i dettagli che renderebbero riconoscibile la trappola.

## Tecnologie

- **Java 25**, invece del 21 di JobFlow. Ha già dentro le firme [ML-DSA](https://openjdk.org/jeps/497), pensate per resistere ai computer quantistici, la [derivazione delle chiavi](https://openjdk.org/jeps/510) e le [chiamate alle funzioni di Linux senza scrivere C](https://openjdk.org/jeps/454), che servono al guardiano.
- **Spring Boot 4.2**, Maven, PostgreSQL, Flyway, Testcontainers, Docker, Angular.
- **Apache MINA SSHD 2.21** per il protocollo SSH. Scriverlo da zero sarebbe un altro progetto.
- **RabbitMQ** dalla tappa 11.

Una tecnologia entra quando si può mostrare il problema che risolve. Il codice è in inglese, commenti e documenti in italiano.

## Le tappe

**Parte 1: la trappola**

| Tappa | Alla fine si vede | Si impara |
|---|---|---|
| 1. Qualcuno bussa | Una password provata con `ssh` compare nel programma. Non entra nessuno | SSH, ciclo di vita di Spring, limiti, testo ostile |
| 2. La memoria | I tentativi restano dopo un riavvio, con le statistiche | PostgreSQL, consegna senza perdite e senza doppioni |
| 3. Su internet | Chi bussa è vero, ma non entra ancora nessuno | Docker, pubblicazione automatica, rete chiusa, metriche, backup |
| 4. Il pannello | I tentativi compaiono in diretta nel browser | Spring Security, passkey, dati in tempo reale |
| 5. Dentro | L'intruso entra nel finto computer e la visita si rivede come un film | Interpretare comandi, file system finto, limiti per ogni comando |
| 6. Il sigillo | Si cambia una lettera di una registrazione e il pannello se ne accorge | Impronte, firme, gestione delle chiavi, certificati tra programmi |
| 7. I file | Un file scaricato da un intruso finisce cifrato in quarantena, con una prima scheda fatta senza eseguirlo | Cifratura, struttura dei programmi Linux, download sicuri |
| 8. Il racconto | Ogni visita ha una spiegazione in italiano, e arriva un avviso sul telefono | Regole, notifiche |

**Parte 2: il laboratorio**

| Tappa | Alla fine si vede | Si impara |
|---|---|---|
| 9. Il processore | Un programma innocuo gira nel processore finto e dà lo stesso risultato di QEMU, l'emulatore di riferimento | Istruzioni, memoria, prestazioni di Java |
| 10. Il Linux finto | Un finto virus innocuo crede di leggere, collegarsi e cancellare. Non succede niente di vero | Chiamate di sistema, file, rete, processi |
| 11. Il referto | Un file catturato arriva da solo al laboratorio, e nel pannello si legge che cosa fa | RabbitMQ, lavori lunghi, errori e ripetizioni |

**Parte 3: vaccini e guardiani**

| Tappa | Alla fine si vede | Si impara |
|---|---|---|
| 12. Il guardiano | In un Linux virtuale, un programma in elenco non parte | Chiamare Linux da Java, permessi, guasti |
| 13. Il vaccino firmato | Il guardiano accetta un vaccino vero e ne rifiuta uno falso, uno superato e uno scaduto | Firme, rotazione delle chiavi, aggiornamenti sicuri come in [TUF](https://theupdateframework.io/security/) |
| 14. Le copie modificate | Un virus con qualche byte cambiato viene riconosciuto lo stesso | Somiglianza tra programmi, falsi allarmi misurati |
| 15. Il giro completo | Un finto virus innocuo entra nella trappola, e un altro computer lo blocca | Tutto insieme |

Ogni parte è completa anche se ci si ferma lì. Le parti 1 e 2 si sviluppano su qualsiasi sistema operativo con Docker. La parte 3 richiede Linux, e va bene virtuale.

Ogni tappa ha un piano breve prima del codice. Le parti 2 e 3 avranno anche un design proprio, da approvare quando ci si arriva.

## Come cresce

Il progetto non ha una fine prevista. La tappa 15 chiude il primo giro completo, che sarà la versione 1.0. Da lì si continua ad aggiungere.

Per poterlo mantenere negli anni:

- ogni tappa chiusa è una versione che funziona, a partire da `v0.1.0`, con due righe su che cosa è cambiato;
- un pezzo nuovo si aggiunge senza riscrivere gli altri: un'altra trappola, un altro processore, un altro modo di riconoscere i virus;
- ogni regola e ogni errore corretto hanno un test, così una modifica fatta tra anni non rompe qualcosa in silenzio;
- le librerie si aggiornano spesso e poco alla volta;
- codice e documenti cambiano nella stessa pull request.

Idee per dopo, non promesse: trappole per siti web, database e dispositivi di casa, processori ARM e x86, sentinelle in paesi diversi, guardiani che riconoscono un virus da come si comporta.

## Tappa 1: qualcuno bussa

Fabio avvia il programma, apre un terminale e scrive `ssh root@localhost -p 2222`. Qualunque password provi viene rifiutata, e compare nel programma con ora, indirizzo e utente. Servono solo il JDK 25 e il comando `ssh`.

### Come funziona

```text
ssh root@localhost -p 2222
  ↓  connessione cifrata
Apache MINA SSHD
  ↓  utente e password
Sentinella: risponde no
  ↓  evento di Spring
Diario: aggiunge una riga
```

- Spring accende il server SSH insieme all'applicazione e lo spegne in ordine.
- L'unico accesso offerto è la password, e la risposta è sempre no.
- Ogni password provata diventa un evento interno, `Attempt`, con identificativo, ora, indirizzo, porta, utente e password.
- Un ascoltatore lo scrive nel diario: un file con una riga JSON per tentativo. Nella tappa 2 un secondo ascoltatore lo manderà alla centrale, senza toccare il server SSH.
- La chiave del server nasce al primo avvio, in una cartella che Git ignora, e poi resta la stessa.
- Utente e password sono testo ostile. Oltre 200 caratteri si tagliano, segnandolo. I caratteri di controllo non arrivano mai grezzi nel diario o sullo schermo.
- Porta, cartella e limiti stanno nella configurazione. Si parte da porta 2222, 100 connessioni in tutto, 30 secondi per provare e 6 password per connessione.

### In che ordine si costruisce

1. Un server che dice no a chiunque.
2. Il diario.
3. I limiti e il testo ostile, uno alla volta, ciascuno con il suo test.
4. Il test che vieta di avviare programmi, e i test su GitHub.

### Finita quando

- [ ] Con il normale `ssh`, tre password sbagliate lasciano tre righe giuste nel diario, in ordine.
- [ ] Non entra nessuno: né con una password, né senza, né con una chiave.
- [ ] Dopo un riavvio `ssh` riconosce lo stesso server, senza avvisi.
- [ ] Un nome utente che contiene un a capo resta una riga sola. Il normale `ssh` si rifiuta di mandarlo, quindi il test usa un client scritto in Java.
- [ ] Chi si collega e non dice niente viene staccato allo scadere del tempo.
- [ ] Oltre il numero massimo, una nuova connessione viene chiusa subito e le altre continuano.
- [ ] Dopo lo spegnimento il programma riparte subito sulla stessa porta.
- [ ] Un test fallisce se qualcuno aggiunge codice che avvia programmi sul computer, anche attraverso le classi già pronte in MINA SSHD.
- [ ] Un test fallisce se la logica dipende da Spring o da SSH.
- [ ] Tutti i test partono con un comando solo, e girano anche a ogni pull request.
- [ ] README, AGENTS.md, CLAUDE.md e CONTEXT.md esistono, come in JobFlow.
- [ ] Fabio spiega a voce come funziona, compresi i limiti.

Fuori dalla tappa 1: database, pannello, Docker, internet e il finto Ubuntu.

## Prima di andare su internet (tappa 3)

- Le regole del fornitore permettono una trappola come questa. Se non è scritto, si chiede prima.
- Il prezzo è ricontrollato. A dicembre 2026 un server con 4 GB di memoria costa circa 7-8 € al mese, IVA compresa. Fino alla tappa 3 non si spende niente.
- È deciso per quanto tenere gli indirizzi IP, che possono essere dati personali. Questo documento non è un parere legale.
- L'accesso vero al server usa un'altra porta e solo una chiave.
- La sentinella può parlare con la centrale e con nient'altro.
- La centrale non è raggiungibile da internet. Fabio ci arriva con un collegamento privato, per esempio una VPN, e dalla tappa 4 lo stesso vale per il pannello.
- Il diario della sentinella si svuota quando la centrale ha ricevuto tutto.
- C'è un limite di connessioni anche per singolo indirizzo.
- La sentinella si presenta come un vero server Ubuntu, non come una libreria Java.
- C'è un avviso se la sentinella smette di rispondere, e un modo per spegnerla da lontano.

## Che cosa è già stato provato

Sono prove usa e getta del 24 dicembre 2026. Il loro codice non entra nel progetto.

| Prova | Risultato |
|---|---|
| Java 25, Spring Boot 4.2.1 e Apache MINA SSHD 2.21.0 insieme | Compilano e funzionano |
| I comportamenti chiesti alla tappa 1: tentativi, accessi rifiutati, riavvio, a capo, silenziosi, porta piena | Ottenuti tutti, provando a mano. Il limite di sessioni già pronto nella libreria non basta: conta solo chi è già entrato |
| ArchUnit 1.5.1 su Java 25 | Boccia il codice che avvia programmi e una logica che dipende da Spring |
| Che cosa sa già fare la libreria SSH | MINA SSHD ha due classi che avviano programmi veri, per la shell e per X11. Un test che cerca solo `ProcessBuilder` nel nostro codice non si accorge di chi usa quella shell: va vietata anche lei |
| Una demo della trappola, con quattro visite finte | Il normale `ssh` la usa come un server vero. Un comando `grep` costruito apposta poteva bloccarla: da qui la regola 4 |
| Un guardiano in solo Java, su un Linux vero | Blocca un finto virus prima che parta, anche se cambia nome, e rifiuta un vaccino ritoccato |
| Un guardiano che si blocca senza morire | I programmi restano fermi ad aspettarlo. Ripartono appena viene chiuso. Da qui la regola 9 |
| Un processore MIPS in Java | Stesso risultato di QEMU dopo 217 milioni di istruzioni, a circa 160 milioni al secondo |
| Un finto virus innocuo nel computer finto | Si vedono il file letto, il server contattato e il file cancellato, e niente di questo succede davvero |

Non è stato provato niente con virus veri. Il guardiano sorvegliava una cartella sola, non tutto il computer. La trappola non è mai stata esposta a internet.

## Come si lavora

- L'assistente scrive il codice, a pezzi piccoli. Prima di ogni pezzo spiega quale problema risolve.
- La code review si fa insieme, sulla pull request. Quando se la sente, Fabio la fa prima da solo e poi si confronta.
- Fabio prova ogni pezzo, chiede quello che non torna e decide la direzione. Quando ne ha voglia, scrive lui.
- Si passa al pezzo dopo quando Fabio saprebbe spiegare quello appena fatto. Andare piano va bene.
- Una tappa alla volta, in pull request piccole, da branch brevi che partono da `main`. In `main` entra solo quello che Fabio ha letto e approvato.
- Ogni scelta importante lascia una nota breve: problema, alternative, decisione, conseguenze.

## Deciso da Fabio

- Un progetto lungo e serio in Java e Spring Boot, su sicurezza, crittografia e sistema operativo.
- Il ciclo intero, dalla trappola ai guardiani, nell'ordine descritto qui.
- Microservizi solo se servono.
- L'assistente scrive il codice. Fabio lo segue, fa la code review e decide che cosa entra.
- Il progetto deve poter crescere e restare in vita per anni, anche andando piano.
- Il nome Lagrange.
- Un pannello con un aspetto da cyber security.

## Proposte da controllare

Queste scelte non sono ancora passate da Fabio. Se una non va, si cambia prima di arrivarci.

1. Ogni vaccino lo approva e lo firma Fabio, dal suo computer. Niente arriva ai guardiani da solo.
2. Le password provate si salvano in chiaro, perché servono alle statistiche. Non si pubblicano mai.
3. Gli indirizzi IP si cancellano dopo 90 giorni.
4. Le spiegazioni in italiano nascono da regole scritte nel progetto, senza servizi di AI esterni.
5. Il primo processore finto è un MIPS a 32 bit, il più semplice tra quelli usati dai virus per router. Il secondo si sceglie guardando i file catturati.
6. Il guardiano non usa Spring.
7. GitHub Actions esegue i test a ogni pull request, già dalla tappa 1.
8. La licenza è MIT, come in JobFlow.
9. L'architettura esagonale entra dalla tappa 2, nella centrale. Nella tappa 1 le classi sono ancora poche.

## Da decidere più avanti

| Decisione | Quando |
|---|---|
| Sentinella e centrale sulla stessa macchina o su due | Prima della tappa 3 |
| Fornitore del server | Prima della tappa 3 |
| Come arrivano gli avvisi sul telefono | Tappa 8 |
| Il secondo processore finto | Dopo la tappa 11 |
| Nome del repository, che oggi è `project-galaxy` | Quando vuole Fabio |

## Lasciato a chi sviluppa

- Nomi delle classi, package di base, modello dati.
- Come contare le connessioni e come provare gli accessi nei test.
- Librerie per test, metriche e pannello, sulle versioni del momento.

## Limiti noti

- Gli intrusi saranno quasi sempre programmi automatici, spesso ripetitivi.
- Un intruso attento può accorgersi che il server è finto. Il codice è pubblico e aiuta anche lui.
- Il sigillo dimostra che una registrazione non è stata cambiata, finché nessuno ruba la chiave.
- I virus arrivano [per molti processori diversi](https://www.virusbulletin.com/virusbulletin/2018/12/vb2018-paper-tracking-mirai-variants/), e all'inizio se ne copre uno. Alcuni non gireranno comunque: chiederanno funzioni che mancano, o capiranno di essere osservati.
- Fino alla tappa 14 il guardiano riconosce solo un file identico. Nella prova è bastato un byte in più per passare.
- Il guardiano della prova si aggira lanciando il virus attraverso il caricatore di Linux, o passando uno script a `bash`. Le contromisure vanno nel design della parte 3.
