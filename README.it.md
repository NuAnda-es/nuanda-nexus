# NuAnda Nexus

**Client SFTP per gestire siti web.** NuAnda Nexus è un client SFTP, FTPS e FTP per Windows e Mac, fatto per chi segue molti siti insieme. Clienti, siti e server stanno in una sola finestra. Prima di sostituire un file ne conserva una copia: se una pubblicazione va male, torni alla versione precedente.

[Pagina del programma e prova gratuita di 3 giorni](https://nuanda2.com/it/software/nuanda-nexus) · In spagnolo: [README.md](README.md) · In catalano: [README.ca.md](README.ca.md)

> In questo repository c'è la documentazione di NuAnda Nexus: cosa fa, domande frequenti e segnalazioni di errori. Qui non si scarica il programma.

![NuAnda Nexus](https://nuanda2.com/img/nuanda-nexus-it.webp)

## Che cos'è un client SFTP

Un client SFTP è il programma che collega il tuo computer al server dove si trova il tuo sito. Ti fa vedere le cartelle del server, caricare file nuovi, scaricare quelli che ci sono già e cambiarne i permessi.

Quasi tutti i client SFTP fanno bene questa parte. Il difficile comincia quando segui venti o trenta siti: trovare la connessione giusta, non confondere la copia di prova con il sito vero e sapere cosa c'era in un file prima di cambiarlo. NuAnda Nexus è nato per questo.

## Tutti i clienti e i server in una finestra

A sinistra hai l'elenco dei clienti. Dentro ognuno ci sono i suoi siti e i suoi server, che puoi raggruppare in cartelle: hotel, ristoranti o quello che ti serve. Scrivi qualche lettera nella ricerca e arrivi al sito che cerchi.

![Client SFTP NuAnda Nexus con l'elenco dei clienti, i file del computer, quelli del server e i trasferimenti](https://nuanda2.com/img/nuanda-nexus-paneles-it.webp)

Le etichette colorate evitano molti spaventi. Un sito in sviluppo si distingue a colpo d'occhio da uno in produzione, e puoi creare etichette tue. Ogni server si apre nella sua scheda.

## SFTP, FTPS o FTP: quale connessione scegliere

Dipende da cosa offre il tuo hosting. NuAnda Nexus lavora con tutte e tre:

- **SFTP**: è cifrato ed è quello che Nexus propone di base. La prima volta ti mostra l'impronta del server e, se un giorno cambia, si ferma e ti avvisa. Puoi entrare con la password o con una chiave SSH.
- **FTPS**: è FTP con la cifratura. Nexus controlla il certificato del server.
- **FTP**: non cifra niente, nemmeno la password. Usalo solo se il tuo hosting non offre altro. Nexus ti chiede di autorizzarlo.

## Modificare un file del server senza scaricarlo

Per correggere un numero di telefono o una riga di codice non serve aprire un altro programma. Selezioni il file, lo cambi nel pannello accanto e lo salvi con Ctrl+S (⌘S su Mac).

![Modifica di un file PHP del server in NuAnda Nexus, con le versioni precedenti a portata di mano](https://nuanda2.com/img/nuanda-nexus-editor-it.webp)

Se qualcun altro ha modificato lo stesso file mentre lo tenevi aperto, Nexus se ne accorge prima di salvare. E quando il lavoro è più lungo, lo apri con NuAnda Orbita, il nostro editor web.

## Confrontare le versioni prima di tornare indietro

Quando qualcosa smette di funzionare, per prima cosa bisogna sapere che cosa è cambiato. NuAnda Nexus mette a sinistra la versione conservata e a destra quella del server, con le differenze a colori.

![Confronto su due colonne tra la versione conservata di un file e quella del server in NuAnda Nexus](https://nuanda2.com/img/nuanda-nexus-comparar-it.webp)

Da lì recuperi il file intero o solo il blocco che non va, e il resto delle tue modifiche rimane com'è.

## Time Machine: annullare un'intera pubblicazione

Le tre copie per file funzionano sempre. Time Machine fa di più ed è facoltativa: resta spenta finché non la accendi su un sito.

![Time Machine di NuAnda Nexus con le pubblicazioni conservate e i file da ripristinare](https://nuanda2.com/img/nuanda-nexus-time-machine-it.webp)

Da quel momento conserva ogni pubblicazione che fai con Nexus: file caricati, modificati, eliminati o spostati. Se carichi sette file e il sito si rompe, li riporti tutti insieme com'erano prima, oppure ne scegli solo alcuni. Puoi anche esportare una copia in ZIP.

Time Machine conserva quello che cambi da Nexus, non il sito intero né il database. Per quello serve ancora un backup completo, come quello compreso nella nostra manutenzione del sito web.

## Un'alternativa a FileZilla per chi segue molti siti

Se usi già FileZilla non devi riscrivere le connessioni: NuAnda Nexus importa i siti salvati, anche quando sono protetti da una password principale.

Le password passano in un archivio cifrato sul tuo computer. Puoi conservare a parte una chiave di recupero, nel caso cambiassi computer.

## Come caricare file con SFTP passo dopo passo

1. **Crea il sito.** Premi «Nuovo» e scrivi il server, l'utente e la password o la chiave che ti ha dato il tuo hosting.
2. **Controlla l'impronta.** La prima volta che ti colleghi, Nexus te la mostra per confermarla.
3. **Cerca la cartella.** A sinistra ci sono i tuoi file e a destra quelli del server.
4. **Trascina i file** nel pannello del server. Se uno esiste già, scegli se sostituirlo, saltarlo o tenere entrambi.
5. **Guarda il sito.** Se qualcosa non va, recupera la versione precedente.



## Cosa fa

- **Due pannelli, computer e server.** I tuoi file da una parte e quelli del server dall'altra. Li sposti trascinandoli o con le frecce, e puoi tenere un solo pannello quando vuoi vedere il file accanto.
- **Rubrica di clienti e siti.** Ogni cliente con i suoi siti e server, in cartelle e con i colori. Le etichette dicono se un sito è in produzione o in sviluppo, e puoi scriverne di tue.
- **Modifica con anteprima.** Apri un file del server, lo correggi e lo salvi con Ctrl+S (⌘S su Mac). Le immagini si vedono senza scaricarle a mano.
- **Confronto tra versioni.** La versione conservata e quella del server, su due colonne e con le modifiche evidenziate. Puoi recuperare anche un solo blocco di codice.
- **Tre copie di ogni file.** Prima di sostituire un file, Nexus ne conserva la versione precedente sul computer. Tiene le ultime tre.
- **Accessi cifrati.** Password e chiavi restano in un archivio cifrato sul tuo computer, protetto da Windows o dal Portachiavi di macOS.

## Per chi è

Per agenzie, sviluppatori e tecnici che seguono i siti di più clienti e devono trovare subito il server giusto. Anche per chi ha un solo sito e vuole poter annullare una modifica.

## Sistemi

Windows, macOS

## Installazione

**Windows.** L'installatore non ha un certificato di firma del codice: se Windows SmartScreen lo ferma, premi «Ulteriori informazioni» › «Esegui comunque».

**Mac.** L'installatore non ha un certificato Apple: se macOS lo blocca la prima volta, fai clic con il tasto destro sul file e scegli «Apri».

Poi apri il programma e vai in **Impostazioni › Inserisci codice** per attivare il codice ricevuto per email.

## Domande frequenti

**Che differenza c'è tra SFTP e FTP?**  
L'SFTP cifra la connessione, compresi la password e i file. L'FTP non cifra niente. Se il tuo hosting li offre entrambi, usa SFTP.

**Posso importare i miei siti da FileZilla?**  
Sì. NuAnda Nexus importa i siti salvati in FileZilla, anche se usi una password principale.

**Dove restano le mie password?**  
Sul tuo computer, in un archivio cifrato protetto da Windows o, su Mac, dal Portachiavi. Non vengono inviate a NuAnda.

**Che differenza c'è con NuAnda Orbita?**  
Orbita è un editor di pagine web collegato al server. Nexus serve a organizzare molti siti, spostare file e tornare a una versione precedente. Si possono usare insieme: da Nexus apri un file in Orbita.

**Time Machine sostituisce il backup?**  
No. Conserva i file che cambi da Nexus, ma non il sito completo né il database. Serve comunque un backup a parte.

**Funziona su Mac?**  
Sì. C'è un installatore per Windows e uno per Mac con chip Apple (M1 o successivo) e macOS 13 o successivo.

**Cosa faccio se il Mac non apre l'installatore?**  
L'installatore per Mac non ha un certificato Apple: viene firmato sul tuo Mac durante l'installazione. La prima volta fai doppio clic sul file .pkg e chiudi l'avviso di macOS. Poi vai in Impostazioni di Sistema › Privacy e sicurezza, fai clic su «Apri comunque» e conferma con la password del Mac.

**In quali lingue è il programma?**  
In italiano, spagnolo e catalano. La scegli durante l'installazione e puoi cambiarla dopo nelle impostazioni.

**Quanto costa?**  
39,90 € all'anno, IVA esclusa. Prima puoi provarlo gratis per 3 giorni, senza carta.

## Novità

**Versione attuale: 0.7.4** (23/12/2026). Tutte le versioni: [CHANGELOG.it.md](CHANGELOG.it.md).

### 0.7.4 · 23/12/2026

- Doppio clic sul nome del dominio per collegarti.
- Se il collegamento non riesce, il motivo resta visibile.
- Se la rubrica è stata ricominciata da vuota, puoi recuperare i siti di prima.

### 0.7.3 · 23/12/2026

- Su Mac i siti restano accessibili anche dopo gli aggiornamenti.
- Se il Mac nega la chiave, Nexus spiega cosa fare e permette di riprovare.

### 0.7.2 · 22/12/2026

- Puoi esportare un solo sito, o solo quelli che scegli, in un file cifrato da aprire con NuAnda SFTP Bridge o con Nexus su un altro computer.

## Hai trovato un errore o vuoi una funzione?

Apri una segnalazione in [Issues](../../issues) indicando versione del programma, sistema e cosa è successo. Non inserire password né dati di accesso.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com/it/](https://nuanda2.com/it/)
