<!-- S01 -->
A novembre 2026 è girata una voce online.
Uno dei grandi laboratori di IA, si diceva,
aveva violato in silenzio RSA,
una delle serrature più vecchie
che Internet usa ancora.

<!-- S02 -->
Elon Musk ha risposto:
«L'ho sentito da diverse persone.»
Un noto informatico ha scritto
di essere «praticamente certo»
che i laboratori avessero in mano rivelazioni esplosive
sulla crittografia.

<!-- S03 -->
Poi, il 2 dicembre,
la Casa Bianca, la NSA e la CISA
hanno diffuso una dichiarazione congiunta.
Aziende americane di IA, diceva,
avevano comunicato scoperte
che hanno un impatto su parte della crittografia
in uso oggi.

<!-- S04 -->
Quale crittografia?
Non l'hanno detto.

<!-- S05 -->
Allora, quanto è vicina l'IA
a violare la crittografia di Internet?
Partiamo dalla parte
che possiamo davvero misurare.

<!-- S06 -->
A settembre 2026
è caduto un record pubblico.
Un ricercatore che usava Claude,
il modello di IA di Anthropic,
sui computer di Anthropic,
ha scomposto il più grande numero RSA
mai scomposto pubblicamente.

<!-- S08 -->
Per capire cosa significa quel record,
dobbiamo vedere cos'è davvero RSA.

<!-- S09 -->
Prendi due numeri primi
e moltiplicali tra loro.
È facile.
Un telefono lo fa con numeri enormi
in una frazione di secondo.

<!-- S10 -->
Ora fallo al contrario.
Ecco il prodotto.
Trova i due numeri primi.

<!-- S11 -->
Per 15 è 3 per 5.
Per un numero di 617 cifre,
nessuno conosce un modo rapido per farlo.

<!-- S11b -->
Perché devono essere numeri primi?
Un numero primo non si può scomporre
in un prodotto di numeri più piccoli.
Quindi il prodotto di due grandi primi
si scompone in un solo modo:
di nuovo in quei due.
Non c'è nessun fattore piccolo da trovare prima.

<!-- S11c -->
E non puoi semplicemente provarli tutti.
Il numero di primi di quella grandezza
è all'incirca un 1 seguito da 305 zeri.
Sono molti di più degli atomi
dell'intero universo.

<!-- S12 -->
Ecco tutto il trucco.
Il numero grande è pubblico.
I due primi restano segreti.
Chi li conosce può firmare a nome tuo
e leggere quello che ti hanno mandato.

<!-- S13 -->
Un numero di 617 cifre come questo
si chiama RSA-2048.
Chiavi di questa dimensione si usano ancora ogni giorno,
per esempio in molti dei certificati
con cui i siti web dimostrano chi sono.

<!-- S14 -->
Quindi il modo più diretto per violare RSA
è scomporre quel numero pubblico
nei suoi due primi.
È in questo che consistono i record.

<!-- S15 -->
La gente ci prova
da quasi cinquant'anni.
E c'è una classifica sempre aperta:
un elenco di numeri pubblicati come sfida,
ognuno più grande del precedente.

<!-- S16 -->
A febbraio 2020
un gruppo di sei ricercatori
ha scomposto un numero di 829 bit.
Ci è voluto l'equivalente
di 2700 anni di lavoro
di un solo core di processore,
distribuiti su tante macchine.

<!-- S17 -->
Poi più niente.
Per sei anni
quel record ha resistito.

<!-- S18 -->
Il 3 settembre 2026
è caduto.
Eric Lu,
lavorando con un agente di IA chiamato Devin,
ha scomposto un numero di 862 bit.

<!-- S19 -->
Sedici giorni dopo
è caduto di nuovo.
Steve Weis, lavorando con Claude,
ne ha scomposto uno di 896 bit.

<!-- S20 -->
Sei anni di niente,
poi due record in sedici giorni,
entrambi con l'IA.

<!-- S21 -->
Se guardi solo questo,
sembra ovvio dove si andrà a finire.

<!-- S22 -->
Ma guarda cosa ha fatto davvero l'IA.

<!-- S23 -->
Entrambi i record si basano sullo stesso metodo:
il crivello dei campi di numeri generale.
È il modo migliore che si conosca
per scomporre un numero grande,
e lo è dagli anni '90.

<!-- S24 -->
Nessuna delle due IA ne ha trovato uno nuovo.
Lu ha scritto che non c'erano
in sostanza progressi algoritmici.
Weis ha scritto che il lavoro non aveva
migliorato in modo significativo il metodo in sé.

<!-- S25 -->
Quello che ha fatto l'IA è ingegneria.
Ha riscritto il software
per farlo girare sui chip grafici
invece che sui normali processori.

<!-- S26 -->
Poi ha fatto girare il calcolo
nei tempi morti tra un lavoro e l'altro,
su macchine che altrimenti
sarebbero rimaste ferme.

<!-- S27 -->
Weis ha usato fino a 2048 chip,
per una decina di giorni.
Il calcolo di Lu sarebbe costato
circa 400.000 dollari ai prezzi di mercato.

<!-- S28 -->
È un progresso vero.
In entrambi i casi, un ricercatore e un'IA
hanno adattato software specialistico
a hardware nuovo,
e battuto un record vecchio di sei anni.

<!-- S29 -->
Ma è lo stesso vecchio metodo,
che gira più veloce.
E a forza di andare più veloce, si sbatte contro un muro.

<!-- S30 -->
Ogni bit in più
non aggiunge una quantità fissa di lavoro.
Il lavoro cresce molto più in fretta
del numero.

<!-- S31 -->
Passare da 896 bit a 1024
rende il compito circa 30 volte più difficile.
Lu ha stimato che scomporre
un numero di 1024 bit oggi
costerebbe circa 30 milioni di dollari.

<!-- S32 -->
E passare da 1024 a 2048,
la dimensione che protegge davvero il web,
lo rende ancora
circa un miliardo di volte più difficile.

<!-- S33 -->
Un miliardo di volte 30 milioni di dollari.
Sono centinaia di volte
l'intera economia mondiale.

<!-- S34 -->
Tutti e due i ricercatori l'hanno detto chiaramente.
I loro record non mettono a rischio
le chiavi standard di 2048 bit di oggi.

<!-- S35 -->
Quindi, con questo metro,
l'IA non è affatto vicina.

<!-- S36 -->
Ma ci sono due intoppi.

<!-- S37 -->
Il primo sono le vecchie chiavi.
Weis ha scritto che il suo calcolo dimostra
che le chiavi di 1024 bit ora sono alla portata
di molte organizzazioni
con tanti chip grafici
quanti ne ha un intero data center.

<!-- S38 -->
Quelle chiavi sono state ritirate anni fa.
Ma ritirate non vuol dire sparite.
Alcuni vecchi dispositivi e sistemi
le usano ancora,
e non sempre si possono aggiornare.

<!-- S38b -->
Se anche tu usi ancora una chiave di 1024 bit,
per esempio una vecchia chiave di accesso SSH,
è il momento giusto per sostituirla.

<!-- S39 -->
A novembre 2026
Google DeepMind ha riferito
che alcuni agenti di IA avevano trovato nuovi modi
per attaccare proprio quelle chiavi.

<!-- S40 -->
Uno prendeva di mira il modo in cui RSA firma,
senza nemmeno scomporre il numero.
Sulla carta, rendeva la falsificazione di una firma
circa 1600 volte più economica,
in una situazione particolare.
Messo in pratica, su un test noto,
ha ridotto il lavoro
di circa tre volte e mezzo.

<!-- S41 -->
L'altro invece puntava proprio ai numeri.
Se stai già scomponendo
molte chiavi di questa dimensione,
scomporne una in più costerebbe
circa 30 volte meno.
Di nuovo, solo sulla carta.

<!-- S42 -->
Nessuno dei due tocca le chiavi di 2048 bit.
Ma nota cosa è cambiato.
Stavolta l'IA non si è limitata
a far girare più veloce un vecchio metodo.
Ha trovato un approccio matematico migliore.
Almeno sulla carta.

<!-- S43 -->
Ed è questo il secondo intoppo.

<!-- S44 -->
Tutto quello che abbiamo misurato finora
presuppone che il metodo resti lo stesso.
Migliora solo l'hardware.

<!-- S45 -->
Nessuno ha mai dimostrato
che scomporre numeri grandi sia difficile.
Sappiamo solo che nessuno
ha ancora trovato un modo rapido.

<!-- S46 -->
E siamo già stati sorpresi in passato.

<!-- S47 -->
Nel 1977 i tre inventori di RSA
lanciarono una sfida su Scientific American:
un messaggio chiuso con un numero
di 129 cifre.

<!-- S48 -->
Uno di loro, Ron Rivest,
stimò che scomporre
un numero più o meno di quella grandezza avrebbe richiesto
40 milioni di miliardi di anni.

<!-- S49 -->
Diciassette anni dopo
era fatta.

<!-- S50 -->
Nel 1994
circa 600 volontari lavorarono insieme.
Il calcolo vero e proprio richiese otto mesi.
Il messaggio nascosto diceva:
«Le parole magiche sono squeamish ossifrage.»

<!-- S51 -->
I computer erano diventati più veloci, sì.
Ma soprattutto era cambiato il metodo.
La stima non si è rivelata sbagliata solo di qualche bit.
Si è rivelata sbagliata
perché qualcuno ha avuto un'idea migliore.

<!-- S52 -->
Quindi «quanto è vicina»
non si misura davvero in bit.
Un metodo migliore
non è né un bit più vicino, né un bit più lontano.
O esiste,
o non esiste.

<!-- S53 -->
Ed è qui che torna la voce.

<!-- S54 -->
Lo scienziato che aveva detto
«praticamente certo»
ha aggiunto poi che ciò di cui era sicuro
restava ben lontano da un modo rapido
per fattorizzare numeri grandi.
Una voce, ha scritto,
è una voce è una voce.

<!-- S55 -->
Ma il 5 dicembre
Anthropic e OpenAI
hanno diffuso una dichiarazione congiunta.

<!-- S56 -->
Ricercatori delle due aziende,
lavorando separatamente,
avevano trovato punti deboli
«in una parte della crittografia
che protegge Internet»,
mentre testavano modelli
non ancora pubblici.

<!-- S56b -->
Li avevano segnalati
al governo degli Stati Uniti.
Erano queste le scoperte
dietro la dichiarazione del 2 dicembre.

<!-- S57 -->
I punti deboli, hanno scritto,
«sono nella matematica di fondo
e sono sempre esistiti».

<!-- S58 -->
Hanno detto che queste scoperte
non sono una minaccia immediata per il pubblico,
e che non toccano
i nuovi standard post-quantistici,
che «si basano su principi matematici diversi
che non hanno gli stessi punti deboli».

<!-- S58b -->
Non hanno detto
quale crittografia è colpita.
E non renderanno pubblico il metodo.

<!-- S59 -->
Hanno detto però un'altra cosa.
Le due aziende anticipano
il passaggio dei propri sistemi
alla crittografia post-quantistica,
pensata per resistere ai futuri computer quantistici.
Era previsto tra diversi anni,
sarà nel primo semestre del 2027.

<!-- S59b -->
E i computer quantistici cosa c'entrano?
Nel 1994 un matematico, Peter Shor,
trovò un modo rapido per scomporre numeri grandi.
Ma serve un grande computer quantistico,
e nessuno ne ha ancora costruito uno abbastanza grande.

<!-- S59c -->
Crittografia post-quantistica vuol dire serrature nuove,
costruite su una matematica diversa,
che nessun metodo noto riesce a scassinare in fretta,
su nessun tipo di computer.

<!-- S60 -->
Niente di tutto questo significa che RSA sia stato violato.
Ci dice solo cosa stanno facendo le due aziende
con i propri sistemi.

<!-- S63 -->
Allora, quanto è vicina l'IA
a violare la crittografia di Internet?

<!-- S64 -->
Con la forza bruta,
è a una distanza impossibile.
Con un'idea nuova,
fuori dai laboratori nessuno lo sa.

<!-- S65 -->
Quindi la vera domanda non è
quanto sia difficile scassinare la serratura oggi.
È quanto in fretta possiamo cambiare le serrature,
una volta che qualcuno avrà l'idea.

<!-- S66 -->
Allora ecco una domanda per te.
Se un laboratorio trovasse un modo
per violare la crittografia che usano tutti,
dovrebbe pubblicare il metodo
o tenerlo segreto?
Fammelo sapere nei commenti.
