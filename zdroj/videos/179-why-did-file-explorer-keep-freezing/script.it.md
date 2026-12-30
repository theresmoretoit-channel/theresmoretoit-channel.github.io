<!-- S01 -->
A novembre 2026,
Microsoft aveva una buona notizia
per chi usa Windows 11.
Esplora file, diceva,
era diventato molto più veloce.

<!-- S02 -->
L'azienda aveva finalmente scoperto
perché continuava a bloccarsi,
a rallentare e a mostrare
indicatori di caricamento infiniti.

<!-- S03 -->
E la soluzione?
Gran parte delle operazioni che possono richiedere
la rete o il disco
sono state spostate fuori dal thread
che gestisce l'interfaccia utente.

<!-- S04 -->
Aspetta.
Facevano girare quella roba
sul thread dell'interfaccia?

<!-- S05 -->
A quanto pare, sì.
Controllare se un file era disponibile
su OneDrive poteva bloccare
proprio il thread che disegna la finestra
e risponde ai tuoi clic.

<!-- S06 -->
Per la maggior parte dei programmatori che creano
applicazioni grafiche,
è una delle primissime regole
che imparano.

<!-- S07 -->
Allora come fa una delle più grandi
aziende di software al mondo
a ritrovarsi a correggerlo nel 2026,
in uno dei suoi programmi più usati?
E perché la soluzione non è semplice come
«basta usare un altro thread»?

<!-- S08 -->
Partiamo dalle basi.
La maggior parte delle applicazioni grafiche
ha un unico thread principale
per l'interfaccia utente.

<!-- S09 -->
Gestisce i clic del mouse,
l'input da tastiera e gli eventi della finestra,
e tiene aggiornato
quello che vedi sullo schermo.

<!-- S10 -->
Fai clic su una cartella.
L'applicazione deve accorgersi del clic,
aprire la cartella, mostrarne il contenuto,
e restare pronta per qualunque cosa farai dopo.

<!-- S11 -->
Tutto questo passa dal thread dell'interfaccia.
E un thread può fare
una sola cosa alla volta.

<!-- S12 -->
Se si mette ad aspettare qualcosa di lento,
non può rispondere al tuo mouse
mentre aspetta.
La finestra è ancora lì,
ma smette di reagire.

<!-- S13 -->
Fai clic.

<!-- S13b -->
Non succede niente.

<!-- S13c -->
Fai di nuovo clic.

<!-- S13d -->
Ancora niente.

<!-- S14 -->
Dopo circa cinque secondi,
Windows decide
che la finestra non risponde,
e lo scrive nella barra del titolo.

<!-- S15 -->
Il tuo processore potrebbe essere quasi inattivo.
Il tuo SSD potrebbe funzionare benissimo.
Non importa.
L'unico thread che parla con te
è occupato ad aspettare.

<!-- S16 -->
Ecco perché una delle prime regole
per costruire un'interfaccia grafica è:
non far mai aspettare il thread dell'interfaccia
per qualcosa che potrebbe essere lento.

<!-- S17 -->
Un disco lento. Un'unità di rete.
Un server remoto. Un calcolo pesante.
Quel lavoro va fatto altrove,
in un thread in background,
o tramite una chiamata asincrona.

<!-- S18 -->
Che tu abbia iniziato con C++ Builder,
con Qt o con un'app Android,
ti sei scontrato presto con questa regola.

<!-- S19 -->
Android ne controlla addirittura il rispetto.
Se il thread principale di un'app non risponde
all'input per circa cinque secondi,
il sistema propone di chiudere l'app.

<!-- S20 -->
Perché agli utenti non importa
quanto sia importante il lavoro.
Se un clic non fa niente,
l'applicazione sembra rotta.

<!-- S21 -->
E allora perché non spostare semplicemente
tutte le operazioni lunghe in un altro thread
e chiuderla lì?

<!-- S22 -->
Perché il thread in background
può trovare la risposta,
ma non può semplicemente intervenire sulla finestra
e cambiarla.
Deve restituire il risultato
al thread dell'interfaccia.

<!-- S23 -->
E quando la risposta arriva,
potrebbe non servire più.
Potresti essere già
in un'altra cartella.
Il programma deve accorgersene,
e buttare via la vecchia risposta.

<!-- S24 -->
Nel frattempo, l'interfaccia
deve mostrare qualcosa.
Un segnaposto. Una rotella di caricamento.
Una voce di menu che dice «caricamento».

<!-- S25 -->
Spostare il lavoro in un altro thread
è la parte facile.
La parte difficile è progettare
tenendo conto del momento
in cui non hai ancora la risposta.

<!-- S26 -->
Tienilo a mente,
perché è proprio lì
che Esplora file ha avuto problemi.

<!-- S27 -->
La spiegazione è arrivata da Ian LeGrow,
vicepresidente di Microsoft
responsabile del cuore di Windows,
mentre rispondeva a domande a Microsoft Ignite.

<!-- S28 -->
Un esempio era una domanda
che Esplora file continuava a porsi.
Con le parole di LeGrow:
«Oh, quel file di OneDrive
è disponibile o no?
Lo verifico in rete».

<!-- S29 -->
Pensa a cosa significa.
Apri una cartella.
Alcuni dei file al suo interno
potrebbero esistere solo nel cloud.

<!-- S30 -->
Per scoprirlo potrebbe servire la rete.
E se quel controllo gira sul thread dell'interfaccia,
tutta la finestra aspetta la risposta.

<!-- S31 -->
LeGrow ha citato anche controlli del disco
e altre operazioni
che potrebbero dover accedere
all'archiviazione o alla rete.

<!-- S32 -->
La stessa cosa succedeva
nel menu contestuale.
Alcune voci
dicevano «caricamento, caricamento,
caricamento, caricamento»,
perché stavano recuperando cose
dalla rete.

<!-- S33 -->
Come ha raccontato
il sito tecnologico Windows Latest,
il menu si allungava
e si spostava sotto il cursore
man mano che quelle voci si caricavano,
così la gente cliccava sulla voce sbagliata.

<!-- S34 -->
È la parte difficile di prima.
Il menu è comparso
prima di sapere cosa conteneva,
e poi si è riorganizzato
proprio sotto il tuo cursore.

<!-- S35 -->
Non è solo lento.
È sgradevole da usare.

<!-- S36 -->
LeGrow ha descritto la soluzione
come una grande pulizia.
Molte delle cose che potrebbero richiedere
la rete o un controllo del disco
sono state spostate su thread separati.

<!-- S37 -->
Microsoft dice che così ha eliminato
circa l'80%
delle cause di blocco in Esplora file.

<!-- S38 -->
Nota cosa significa quel numero.
Non significa che Esplora file
sia più veloce dell'80%.
Significa che l'80%
delle cause dei blocchi
è sparito.

<!-- S39 -->
Quindi alcuni blocchi restano.
E per ora, nessuno fuori da Microsoft
ha misurato
quanto aiuti davvero.

<!-- S40 -->
Comunque, guarda in cosa consiste la soluzione.
Non un nuovo motore di rendering.
Non un nuovo file system.
Solo spostare le operazioni lente fuori dal thread
che tiene in vita la finestra.

<!-- S41 -->
Allora come ci era finito
quel lavoro, lì?
Non serve tirare a indovinare.
LeGrow l'ha detto chiaramente:

<!-- S42 -->
«Quello che è successo nel tempo
è che al thread dell'interfaccia sono state aggiunte cose
che non avrebbero dovuto esserci».

<!-- S43 -->
Nel tempo.
Nessuno ha deciso a tavolino
che l'interfaccia
dovesse aspettare la rete.

<!-- S43b -->
Un'azienda con così tanti soldi
e così tanta esperienza
non ha semplicemente dimenticato una regola
che i principianti imparano presto.
Se n'è allontanata,
una piccola aggiunta alla volta.

<!-- S44 -->
Esplora file ha decenni di storia.
Non è solo una finestra
che mostra i file sul tuo SSD.

<!-- S45 -->
Gestisce percorsi di rete,
archiviazione cloud, anteprime,
dettagli dei file e menu contestuali,
e molte altre parti di Windows.

<!-- S46 -->
Ognuna è stata aggiunta
da qualcuno, a un certo punto,
e ogni aggiunta
probabilmente sembrava innocua di per sé.

<!-- S47 -->
Si prende una scorciatoia.
Una dipendenza diventa permanente.
Un componente nato semplice
finisce per essere responsabile
di dieci cose che non c'entrano tra loro.

<!-- S48 -->
Un componente ne chiama un altro.
Quello interroga qualcos'altro.
E da qualche parte più avanti nella catena,
una chiamata apparentemente innocua
aspetta la rete.

<!-- S49 -->
Tutto funziona ancora
il più delle volte,
quindi nessuno vuole rischiare
di metterci mano.

<!-- S50 -->
E la gente se n'era accorta.
Nel 2021, prima ancora che uscisse Windows 11,
un tester sui forum della stessa Microsoft
diceva che le cartelle OneDrive in Esplora file
ci mettevano un'eternità ad aprirsi,
e a volte si bloccavano.

<!-- S51 -->
Microsoft ci ha provato,
a far sembrare Esplora file più veloce.
Nel 2025 ha iniziato a testare
il caricamento di Esplora file in background,
prima ancora che tu lo apra.
E a giugno 2026
un aggiornamento ne ha velocizzato l'avvio.

<!-- S52 -->
Così la finestra compare prima.
Ma non aiuta
quando fai clic destro su un file
e una voce del menu va a cercare
qualcosa in rete.

<!-- S53 -->
C'è una differenza
tra far sembrare un'applicazione
più veloce
ed eliminare la causa
per cui continua a bloccarsi.

<!-- S54 -->
Ed è qui che il discorso si fa
più interessante, e va oltre i thread.
Non c'è niente di male
se Esplora file conosce OneDrive.

<!-- S55 -->
Mostrare una piccola icona a nuvola
accanto a un file è integrazione.
È quello che ti aspetteresti
da un file manager moderno.

<!-- S56 -->
Il problema comincia
quando il fatto che OneDrive risponda
decide se Esplora file
può rispondere a te.
Quella non è più integrazione.
È dipendenza.

<!-- S57 -->
Un file manager può lavorare
con un servizio cloud.
Non dovrebbe aver bisogno di quel servizio
solo per aprire una cartella
o mostrare un menu.

<!-- S58 -->
Interroga pure il cloud.
Ma non aspettarlo.
Mostra quello che sai già,
e completa il resto
quando arriva la risposta.

<!-- S59 -->
Se la rete è lenta,
l'icona a nuvola può comparire
un attimo dopo.
La finestra no.

<!-- S60 -->
Quindi il vero problema
non era che Microsoft
non sapesse come rendere
veloce Esplora file.

<!-- S61 -->
Microsoft fa Windows,
gli strumenti che le persone usano
per creare applicazioni Windows,
e la documentazione
che dice loro
di non bloccare il thread dell'interfaccia.

<!-- S62 -->
Il problema era che
una regola di base dell'ingegneria
non è stata fatta rispettare con costanza
mentre il software si evolveva.

<!-- S63 -->
Un'interfaccia reattiva
non dovrebbe essere qualcosa da annunciare
come un miglioramento delle prestazioni.
Dovrebbe essere un requisito
che ogni nuova funzione deve rispettare.

<!-- S64 -->
A volte il miglioramento più utile
non è un'altra funzione.
Non un altro assistente,
un altro pannello di suggerimenti
o un altro menu ridisegnato.

<!-- S65 -->
A volte si tratta semplicemente di fare in modo
che quando qualcuno fa clic su una cartella,
l'applicazione non passi
i tre secondi successivi
ad aspettare la rete.

<!-- S66 -->
Microsoft dice
di averlo ormai fatto in gran parte per Esplora file.
Se si conferma, è una buona notizia.
Vedremo che effetto fa
quando arriverà a tutti.

<!-- S67 -->
Ma la lezione va oltre
un singolo file manager.
Il software non resta valido
solo perché ogni funzione funziona.
Resta valido quando le regole
valgono per la centesima funzione
tanto quanto per la prima.

<!-- S68 -->
Allora, ecco una domanda per te.
Quale programma sul tuo computer
si blocca ancora quando non dovrebbe,
e secondo te
cosa sta aspettando?
Fammelo sapere nei commenti.
