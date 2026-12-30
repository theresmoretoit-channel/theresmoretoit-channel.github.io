<!-- S01 -->
Questo paragrafo parla di campanili.
Chi li costruì nell'Inghilterra medievale,
e come.

<!-- S02 -->
Dei ricercatori hanno dato un testo così
a un piccolo modello di IA
e gli hanno chiesto di continuare a scrivere.

<!-- S03 -->
Poi hanno addestrato un nuovo modello
su ciò che aveva scritto il primo.
Poi un altro,
su ciò che aveva scritto il secondo.

<!-- S04 -->
Nove generazioni dopo,
con lo stesso paragrafo,
il modello ha scritto questo.

<!-- S05 -->
Lepri dalla coda nera.
Lepri dalla coda bianca.
Lepri dalla coda blu.
Lepri dalla coda rossa.
Lepri dalla coda gial...
e qui l'estratto si interrompe, a metà parola.

<!-- S06 -->
A dire il vero, nemmeno il primo modello
era granché.
È minuscolo,
e diceva cose sbagliate sulle chiese
fin dall'inizio.

<!-- S07 -->
Ma il punto non sono gli errori.
Il punto è la deriva.
Ogni generazione imparava
da quella precedente,
e ogni volta
qualcosa andava perso.

<!-- S08 -->
Allora perché un modello dimentica
ciò che un tempo sapeva?
E che cosa dimentica per primo?

<!-- S09 -->
Non impazzisce da un giorno all'altro.
Prima dimentica, in silenzio,
le cose rare.

<!-- S10 -->
Gli statistici chiamano i valori rari
ai bordi di una distribuzione
"code".
Con tutte quelle lepri,
è una coincidenza.
Ma è una bella coincidenza.

<!-- S11 -->
Per vedere quanto in fretta succede,
abbiamo fatto una semplice simulazione
dello stesso meccanismo.
Non l'esperimento dell'articolo.
Solo l'idea che c'è dietro.

<!-- S12 -->
Prendi 10.000 parole.
Poche sono comuni,
la maggior parte è rara.
Scrivi un testo di 100.000 parole,
usando ogni parola tanto spesso
quanto compare davvero.

<!-- S13 -->
Poi costruisci un nuovo elenco di parole
solo da quel testo,
e con quello scrivi il testo successivo.

<!-- S14 -->
Dopo una sola generazione,
il 14% del vocabolario
era sparito.
Ogni parola scomparsa
era una parola rara.

<!-- S15 -->
E perché nessuno se ne accorgerebbe?
In un testo normale, le parole perse
valgono in tutto solo il 2% circa
di tutte le parole usate.

<!-- S16 -->
In questa simulazione,
quando una parola esce dai dati,
non può più essere trasmessa.
La generazione successiva non la vede mai,
quindi non la impara mai.

<!-- S17 -->
Ecco tutto il problema
in una frase.
Un modello vede sempre solo un campione,
e un campione non è mai il quadro completo.

<!-- S18 -->
Ecco il modo più chiaro per vederlo.
La forma più famosa in statistica,
la curva a campana.
La maggior parte dei valori sta al centro,
sempre meno verso i bordi.

<!-- S19 -->
Estrai 100 punti dalla curva.
Calcola da quei punti una nuova curva.
Estrai 100 nuovi punti
da quella curva.
E poi ancora.

<!-- S20 -->
Ogni volta
la nuova curva risulta
un po' troppo larga
o un po' troppo stretta.
Puro caso.
Dovrebbe compensarsi tutto.

<!-- S21 -->
Invece no.
Dopo 50 generazioni,
in un'esecuzione tipica,
i valori lontani dal centro
erano diventati oltre venti volte più rari
rispetto all'inizio.

<!-- S22 -->
Dopo 100 generazioni,
la varianza della curva
era scesa a poco più di un terzo
di quella iniziale.

<!-- S23 -->
E ora arriva la parte strana.

<!-- S24 -->
Abbiamo ripetuto il tutto
10.000 volte.
E se calcoli la media della varianza
su tutte quelle esecuzioni,
resta esattamente dov'era all'inizio.

<!-- S25 -->
Non è una stranezza della nostra simulazione.
Per questo tipo di campionamento ripetuto
è matematicamente garantito.
Eppure quasi ogni singola esecuzione
sta collassando.

<!-- S26 -->
Un'esecuzione dopo l'altra,
le curve si restringono.
E ognuna si sposta altrove.
Una finisce qui.
Un'altra, là.

<!-- S27 -->
La media resta stabile
perché una manciata di esecuzioni
si allarga enormemente
e compensa
tutte quelle che si restringono.

<!-- S28 -->
Dopo 1.000 generazioni,
96 esecuzioni su 100
erano scese sotto un decimo
della varianza iniziale.

<!-- S29 -->
Per questo modello semplice,
i ricercatori hanno dimostrato
dove va a finire.
Con probabilità uno,
la varianza tende a zero.
Ogni esecuzione diventa un unico picco stretto.
Solo che ogni volta è un picco diverso.

<!-- S30 -->
Quindi la media, in fondo, non mente.
Descrive un mondo
in cui nessuna esecuzione va a finire.

<!-- S31 -->
Ed è per questo che è così difficile accorgersene.
Ogni generazione sembra
quasi identica alla precedente.
Ogni passo è minuscolo,
e potrebbe andare in un senso o nell'altro.

<!-- S32 -->
Ma i passi non si annullano.
Si sommano.
E i bordi spariscono per primi.

<!-- S33 -->
Ecco dunque il meccanismo.
La vera domanda è
se questo ciclo si stia verificando davvero.

<!-- S34 -->
Le aziende di IA addestrano i loro modelli
su enormi istantanee del web.
E il web si sta riempiendo
di testi scritti dall'IA.

<!-- S35 -->
Un'analisi ha esaminato 55.000
articoli in inglese
da uno di quegli archivi pubblici del web.
Nel 2025, circa metà dei nuovi articoli
era scritta in gran parte dall'IA.

<!-- S36 -->
Ma non sta più crescendo.
Da circa un anno
resta intorno alla metà.
E i rilevatori di IA a volte segnalano
anche testi scritti da persone,
quindi prendi il numero esatto con cautela.

<!-- S37 -->
Forse ti è capitato di sentire un numero più alto.
Fino al 90% di tutto ciò che c'è online
potrebbe essere generato dall'IA entro il 2026.

<!-- S38 -->
Veniva da un rapporto del 2022
di Europol, l'agenzia di polizia dell'UE.
Quel numero si basava su una nota a piè di pagina
che rimandava a un libro.

<!-- S39 -->
In una versione rivista del 2024
quella frase non c'è più.
Il rapporto dice solo
che il capitolo è stato aggiornato.
E adesso siamo nel 2026.

<!-- S40 -->
Ecco un'altra cosa che vale la pena sapere.
Non abbiamo trovato un solo caso documentato
di un modello di IA commerciale
peggiorato a causa dei testi dell'IA
sul web.

<!-- S41 -->
E l'esperimento dell'inizio
di questo video era piccolo.
Un modello minuscolo, riaddestrato nove volte.
Il collasso completo in un unico picco
è stato mostrato in modelli matematici più semplici.

<!-- S42 -->
Quindi il collasso del modello esiste davvero
come meccanismo.
Se stia succedendo
all'IA che usi oggi
è ancora una questione aperta.

<!-- S43 -->
Quindi la regola ovvia sarebbe:
tenere i testi scritti dall'IA fuori dall'addestramento.
Solo che alcune aziende di IA
fanno l'esatto contrario.

<!-- S44 -->
Nel dicembre 2024,
Microsoft ha rilasciato un modello chiamato Phi-4.
Il 40% del testo
su cui è stato addestrato
era stato scritto da altri modelli di IA.

<!-- S45 -->
Di proposito.
E ha funzionato.
Nei test di Microsoft, ripassare più volte
gli stessi testi scritti dall'IA
ha dato risultati migliori che aggiungere testi nuovi
dal web.

<!-- S46 -->
Quindi l'IA può imparare dall'IA.
Il problema non è quello.

<!-- S47 -->
Non significa che il 40%
sia una quota sicura per tutti.
Ha funzionato grazie al modo
in cui quel testo era stato prodotto.

<!-- S48 -->
Era stato scritto da un modello più potente
di quello che veniva addestrato.
Era filtrato e controllato.
Partiva da testi scritti da persone.
E i dati umani
sono sempre rimasti tra i dati di addestramento.

<!-- S49 -->
Confrontalo con il ciclo
dell'articolo su Nature.
Lì ogni generazione imparava
da quella precedente.
Niente veniva controllato,
e nella versione più drastica
l'originale veniva buttato via.

<!-- S50 -->
E proprio quest'ultimo punto
si rivela il più importante.

<!-- S51 -->
Nel 2024 un altro gruppo
ha ripetuto il ciclo con una sola modifica.
Invece di sostituire i vecchi dati
con quelli nuovi,
ha tenuto tutto
e ha continuato ad aggiungere dati.

<!-- S52 -->
Quando i dati venivano sostituiti,
gli errori continuavano a crescere,
generazione dopo generazione.
Quando i dati si accumulavano,
gli errori si stabilizzavano.
Nei loro calcoli,
l'errore non poteva nemmeno raddoppiare.

<!-- S53 -->
Anche la nostra piccola simulazione concorda.
Basta mantenere 10 valori nuovi
ogni 100,
e la curva non è ancora collassata
nemmeno dopo 1.000 generazioni.

<!-- S54 -->
Quale quota di dati dell'IA sia sicura
è ancora oggetto di discussione.
Per alcuni ricercatori può esserlo la maggior parte,
se viene filtrata.
Un articolo teorico sostiene
che in certe condizioni
può nuocere anche l'1%.

<!-- S55 -->
Ma su una cosa sono d'accordo.
Butta via i dati umani originali
e i bordi spariscono.

<!-- S56 -->
E i bordi non sono solo numeri.
Gli autori dell'articolo su Nature fanno notare
che gli eventi rari sono spesso proprio quelli
che contano per i gruppi emarginati.

<!-- S57 -->
I testi scritti dall'IA non spariranno
da soli.
Se i testi scritti da persone devono durare,
qualcuno deve conservarli
e tenere traccia della loro provenienza.

<!-- S58 -->
Quindi, se l'IA può imparare
dalle proprie creazioni,
come facciamo a garantire
che alla fine non dimentichi
il mondo che l'ha creata?

<!-- S59 -->
Allora ecco una domanda per te.
I dati generati dall'IA dovrebbero,
in qualche caso, sostituire quelli umani
nell'addestramento?
E se sì, dove metteresti il limite?
Fammelo sapere nei commenti.
