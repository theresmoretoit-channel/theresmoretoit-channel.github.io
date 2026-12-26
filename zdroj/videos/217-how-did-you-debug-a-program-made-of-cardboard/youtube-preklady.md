# Lokalizace — 217 „How Did You Debug a Program Made of Cardboard?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.

## Co se NEPŘEKLÁDÁ

- **časy kapitol** (z `work/timing.json`), názvy kapitol se překládají;
- **názvy prací** ve zdrojích a **IMAGE CREDITS**;
- **odstavec o titulcích a americké stopě** je doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** doplní `tools/odkaz_web.py`;
- tagy.

Dale Fisk a Fred Webb bez rodu, stejně jako ve scénářích.

---

## Suomi (`fi`)

```
Miten pahvista tehdystä ohjelmasta etsittiin virheitä?
```

```
Vuoden 1973 tienoilla joku IBM:llä kirjoitti ensimmäisen tietokoneohjelmansa. Tietokone hylkäsi sen. Yksi pilkku puuttui, ja korjaukseen tarvittiin uusi paperi, uusi pala pahvia ja uusi odotus.

Seuraamme tuota yhtä ohjelmaa maailmassa, jossa koodirivi oli kortti, virhe saattoi viedä suurimman osan päivästä ja pudonnut laatikko oli katastrofi. Matkan varrella: nainen, joka huomasi Apollo-ohjelmoijien puuttuvat sulkumerkit, piste, joka teki silmukasta hölynpölyä, potku, jota joku katui, ja pala vuotta 1928, joka on ehkä yhä päätteessäsi.

Näin kerran museossa reikäkortteja ja mietin, miten ihmeessä niillä oli ohjelmoitu. Vanhemmat ihmiset olivat myös kertoneet minulle, että ohjelman ajoa piti odottaa ja mukaan sai kasan paperia ja että virheen löytäminen oli joskus vaikeaa. Virheet kuulemma korjattiin sitten käsirei'ittimellä tai liimaamalla reiän päälle paikka. En elänyt tuota aikaa, mutta sen on täytynyt olla omalla tavallaan kiinnostavaa, joten päätin tutkia sitä.

Muutama huomautus epävarmoista asioista. Dale Fiskin tarina on peräisin yhdestä muistelmasta, ja potkaistun korttipinon tarina on Fiskillekin toisen käden tietoa. Fred Webbin tarina on yhden ihmisen muisto, joka kirjoitettiin muistiin 26 vuotta myöhemmin. Reikäkorttien kanssa työskenneltiin eri paikoissa eri tavoin, joten omat muistosi voivat olla erilaisia. Jos ovat, kuulemme niistä mielellämme.

Lähteet:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/how-did-you-debug-a-program-made-of-cardboard/

LUVUT
00:00 Yksi puuttuva pilkku
00:53 Miten pahvista etsitään virheitä?
01:02 Yksi kortti, yksi rivi
01:55 Missä kohdassa korttia
02:23 Kaikki alkoi lyijykynästä
03:05 Nainen, joka huomasi asioita
03:42 Vaihda pilkku pisteeksi
04:10 Näppäilyvirhe ja avaruusluotain
04:46 Nyt voit ajaa ohjelman. No... et
05:42 Mistä ohjelmistopaikka on peräisin
06:11 Pudota laatikko
06:57 Kunnon potku
07:35 Mikä tappoi pahvin?
08:33 Virheen hinta
08:50 Pahvi ei koskaan kokonaan kadonnut
09:26 Kysymys sinulle

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Français (`fr`)

```
Comment déboguait-on un programme en carton ?
```

```
Vers 1973, chez IBM, quelqu'un écrit son premier programme informatique. L'ordinateur le rejette. Il manque une virgule, et pour corriger ça, il faut une nouvelle feuille de papier, un nouveau morceau de carton et une nouvelle attente.

Nous suivons ce programme dans un monde où une ligne de code était une carte, où un bug pouvait coûter presque une journée et où une boîte renversée était une catastrophe. En chemin : la femme qui repérait les parenthèses oubliées des programmeurs d'Apollo, un point qui a transformé une boucle en n'importe quoi, un coup de pied que quelqu'un a regretté, et le morceau de 1928 qui se trouve peut-être encore dans ton terminal.

Un jour, j'ai vu des cartes perforées dans un musée et je me suis demandé comment diable on avait pu programmer avec ça. Des gens plus âgés m'avaient aussi raconté qu'il fallait attendre l'exécution de son programme et repartir avec une pile de papier, et que l'erreur était parfois difficile à trouver. Les erreurs, disaient-ils, se corrigeaient ensuite avec une perforatrice à main ou une rustine. Je n'ai pas connu cette époque, mais elle devait être intéressante à sa façon, alors j'ai décidé de l'explorer.

Quelques précisions sur ce qui reste incertain. L'histoire de Dale Fisk vient d'un seul récit de souvenirs, et celle de la pile renversée d'un coup de pied y est rapportée de seconde main. L'histoire de Fred Webb est le souvenir d'une seule personne, écrit 26 ans plus tard. On ne travaillait pas partout de la même façon avec les cartes perforées : tes souvenirs sont peut-être différents. Si c'est le cas, raconte-les.

Sources :
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/how-did-you-debug-a-program-made-of-cardboard/

CHAPITRES
00:00 Une virgule manquante
00:53 Comment déboguer du carton ?
01:02 Une carte, une ligne
01:55 L'endroit précis sur la carte
02:23 Tout commençait par un crayon
03:05 La femme qui remarquait les choses
03:42 Remplacer une virgule par un point
04:10 La faute de frappe et la sonde
04:46 Lance ton programme. Euh... non
05:42 D'où vient le patch
06:11 Fais tomber la boîte
06:57 Un grand coup de pied
07:35 Qu'est-ce qui a tué le carton ?
08:33 Le prix d'une erreur
08:50 Le carton n'a jamais vraiment disparu
09:26 Une question pour toi

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Bahasa Indonesia (`id`)

```
Bagaimana Cara Men-debug Program dari Karton?
```

```
Sekitar tahun 1973, seseorang di IBM menulis program komputer pertamanya. Komputer menolaknya. Ada satu koma yang kurang, dan untuk memperbaikinya dibutuhkan selembar kertas baru, selembar karton baru, dan menunggu lagi.

Kita mengikuti satu program itu di dunia tempat satu baris kode adalah satu kartu, satu bug bisa menghabiskan hampir sehari, dan kotak yang jatuh adalah bencana. Di perjalanan: perempuan yang menemukan tanda kurung yang terlewat oleh para programmer Apollo, sebuah titik yang membuat perulangan jadi tak masuk akal, tendangan yang disesali, dan sepotong tahun 1928 yang mungkin masih ada di terminalmu.

Aku pernah melihat kartu berlubang di museum dan bertanya-tanya bagaimana mungkin orang memprogram dengan benda itu. Orang-orang yang lebih tua juga pernah bercerita kepadaku bahwa dulu orang harus menunggu programnya dijalankan dan membawa pergi setumpuk kertas, dan bahwa mencari kesalahannya kadang sulit. Kesalahan, kata mereka, lalu diperbaiki dengan alat pelubang manual atau tambalan. Aku tidak mengalami zaman itu, tetapi pasti menarik dengan caranya sendiri, jadi aku memutuskan untuk menjelajahinya.

Beberapa catatan tentang hal yang tidak pasti. Kisah Dale Fisk berasal dari satu memoar, dan cerita tumpukan kartu yang ditendang pun didengar Fisk dari orang lain. Kisah Fred Webb adalah ingatan satu orang, yang ditulis 26 tahun kemudian. Cara kerja dengan kartu berlubang berbeda-beda di setiap tempat, jadi ingatanmu mungkin berbeda. Kalau begitu, kami ingin mendengarnya.

Sumber:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/how-did-you-debug-a-program-made-of-cardboard/

BAB
00:00 Satu koma yang kurang
00:53 Bagaimana men-debug karton?
01:02 Satu kartu, satu baris
01:55 Posisi di kartu itu penting
02:23 Semua dimulai dari pensil
03:05 Perempuan yang jeli
03:42 Ganti koma dengan titik
04:10 Salah ketik dan wahana antariksa
04:46 Jalankan programmu. Yah... belum
05:42 Dari mana asal istilah patch
06:11 Jatuhkan kotaknya
06:57 Tendangan keras
07:35 Apa yang mematikan karton?
08:33 Harga satu kesalahan
08:50 Karton tak pernah benar-benar pergi
09:26 Pertanyaan untukmu

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Italiano (`it`)

```
Come si faceva il debug di un programma di cartone?
```

```
Intorno al 1973, all'IBM, qualcuno scrisse il suo primo programma. Il computer lo rifiutò. Mancava una virgola, e per rimediare servivano un nuovo foglio di carta, un nuovo pezzo di cartoncino e un'altra attesa.

Seguiamo quel programma in un mondo in cui una riga di codice era una scheda, un bug poteva costare quasi una giornata e una scatola caduta era un disastro. Lungo la strada: la donna che trovava le parentesi mancanti dei programmatori dell'Apollo, un punto che trasformò un ciclo in un'assurdità, un calcio di cui qualcuno si pentì e quel pezzo del 1928 che forse è ancora nel tuo terminale.

Una volta ho visto delle schede perforate in un museo e mi sono chiesto come diavolo si facesse a programmarci. Persone più anziane mi avevano anche raccontato che bisognava aspettare l'esecuzione del programma e portarsi via una pila di carta, e che a volte era difficile trovare l'errore. Gli errori, dicevano, si correggevano poi con una perforatrice manuale o con una toppa. Non ho vissuto quei tempi, ma a modo loro devono essere stati interessanti, così ho deciso di esplorarli.

Qualche nota su ciò che non è certo. La storia di Dale Fisk viene da un solo libro di ricordi, e il racconto del pacco di schede preso a calci è di seconda mano già lì. La storia di Fred Webb è il ricordo di una sola persona, scritto 26 anni dopo. Con le schede perforate si lavorava in modi diversi da un posto all'altro, quindi i tuoi ricordi potrebbero essere diversi. Se è così, raccontaceli.

Fonti:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/how-did-you-debug-a-program-made-of-cardboard/

CAPITOLI
00:00 Una virgola mancante
00:53 Come si fa il debug del cartone?
01:02 Una scheda, una riga
01:55 In che punto della scheda eri
02:23 Si partiva da una matita
03:05 La donna che notava le cose
03:42 Cambia una virgola in un punto
04:10 L'errore di battitura e la sonda
04:46 Esegui il programma. Beh... no
05:42 Da dove viene la patch
06:11 Fai cadere la scatola
06:57 Un gran calcio
07:35 Che cosa uccise il cartone?
08:33 Il prezzo di un errore
08:50 Il cartone non se n'è mai andato del tutto
09:26 Una domanda per te

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Deutsch (`de`)

```
Wie hat man ein Programm aus Karton debuggt?
```

```
Um 1973 schreibt jemand bei IBM ein erstes Computerprogramm. Der Computer weist es zurück. Ein Komma fehlt, und um das zu beheben, braucht es ein neues Blatt Papier, ein neues Stück Karton und erneutes Warten.

Wir folgen diesem einen Programm durch eine Welt, in der eine Zeile Code eine Karte war, ein Fehler fast einen ganzen Tag kosten konnte und eine fallen gelassene Kiste eine Katastrophe war. Unterwegs: die Frau, die den Apollo-Programmierern ihre fehlenden Klammern zeigte, ein Punkt, der aus einer Schleife Unsinn machte, ein Tritt, den jemand bereute, und das Stück 1928, das vielleicht noch in deinem Terminal steckt.

In einem Museum habe ich einmal Lochkarten gesehen und mich gefragt, wie um alles in der Welt man damit programmiert hat. Von Älteren hatte ich außerdem gehört, dass man auf den Programmlauf warten und einen Stapel Papier mitnehmen musste und dass der Fehler manchmal schwer zu finden war. Fehler, so hieß es, wurden dann mit einem Handlocher oder einem Flicken behoben. Ich habe diese Zeit nicht miterlebt, aber sie muss auf ihre Art interessant gewesen sein. Deshalb habe ich beschlossen, sie zu erkunden.

Ein paar Anmerkungen zu dem, was nicht sicher ist. Dale Fisks Geschichte stammt aus einem einzigen Erinnerungstext, und die vom umgetretenen Kartenstapel ist auch dort nur aus zweiter Hand. Fred Webbs Geschichte ist die Erinnerung einer einzelnen Person, aufgeschrieben 26 Jahre später. Mit Lochkarten wurde nicht überall gleich gearbeitet, deine Erinnerungen können also andere sein. Wenn ja, erzähl sie uns gern.

Quellen:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/how-did-you-debug-a-program-made-of-cardboard/

KAPITEL
00:00 Ein fehlendes Komma
00:53 Wie debuggt man Karton?
01:02 Eine Karte, eine Zeile
01:55 Die Stelle auf der Karte zählt
02:23 Es begann mit einem Bleistift
03:05 Die Frau, der Dinge auffielen
03:42 Aus dem Komma wird ein Punkt
04:10 Der Tippfehler und die Raumsonde
04:46 Starte dein Programm. Tja... nein
05:42 Woher der Patch kommt
06:11 Lass die Kiste fallen
06:57 Ein kräftiger Tritt
07:35 Was hat den Karton erledigt?
08:33 Was ein Fehler kostet
08:50 Der Karton ist nie ganz verschwunden
09:26 Eine Frage an dich

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Polski (`pl`)

```
Jak debugowało się program z kartonu?
```

```
Około roku 1973 w IBM powstaje czyjś pierwszy program komputerowy. Komputer go odrzuca. Brakuje jednego przecinka, a poprawka wymaga nowej kartki papieru, nowego kawałka kartonu i kolejnego czekania.

Śledzimy ten jeden program w świecie, w którym wiersz kodu był kartą, błąd mógł kosztować prawie cały dzień, a upuszczone pudło było katastrofą. Po drodze: kobieta, która wyłapywała brakujące nawiasy programistów Apollo, kropka, która zrobiła z pętli bezsens, kopniak, którego ktoś pożałował, i kawałek roku 1928, który może wciąż tkwi w twoim terminalu.

Kiedyś widziałem w muzeum karty perforowane i zastanawiałem się, jak, u licha, dało się na tym programować. Od starszych słyszałem też, że na uruchomienie programu trzeba było poczekać, a potem zabrać ze sobą stertę papieru, i że znalezienie błędu bywało trudne. Błędy, jak mówili, naprawiało się potem ręczną dziurkarką albo łatką. Nie przeżyłem tamtych czasów, ale musiały być na swój sposób ciekawe, więc postanowiłem je zbadać.

Kilka uwag o tym, co nie jest pewne. Historia, którą opowiada Dale Fisk, pochodzi z jednego tekstu wspomnieniowego, a opowieść o kopniętym pliku kart jest w nim z drugiej ręki. Historia, którą opowiada Fred Webb, to wspomnienie jednej osoby, spisane 26 lat później. Z kartami perforowanymi pracowano w różnych miejscach różnie, więc twoje wspomnienia mogą być inne. Jeśli są, chętnie je poznamy.

Źródła:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/how-did-you-debug-a-program-made-of-cardboard/

ROZDZIAŁY
00:00 Jeden brakujący przecinek
00:53 Jak debugować karton?
01:02 Jedna karta, jeden wiersz
01:55 Liczyło się, w którym miejscu karty
02:23 Zaczynało się od ołówka
03:05 Kobieta, która zwracała uwagę na szczegóły
03:42 Zamień przecinek na kropkę
04:10 Literówka i sonda kosmiczna
04:46 Uruchom program. No... nie
05:42 Skąd się wzięła łatka
06:11 Upuść pudło
06:57 Porządny kopniak
07:35 Co zabiło karton?
08:33 Ile kosztuje błąd
08:50 Karton nigdy do końca nie zniknął
09:26 Pytanie do ciebie

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Português (Brasil) (`pt-BR`)

```
Como se depurava um programa feito de papelão?
```

```
Por volta de 1973, alguém na IBM escreveu seu primeiro programa de computador. O computador rejeitou. Faltava uma vírgula, e para corrigir isso era preciso uma nova folha de papel, um novo pedaço de papelão e mais uma espera.

Seguimos esse programa por um mundo em que uma linha de código era um cartão, um erro podia custar quase um dia inteiro e uma caixa derrubada era um desastre. No caminho: a mulher que achava os parênteses esquecidos pelos programadores da Apollo, um ponto que transformou um laço em bobagem, um chute de que alguém se arrependeu e o pedaço de 1928 que talvez ainda esteja no seu terminal.

Uma vez vi cartões perfurados em um museu e fiquei pensando como diabos alguém conseguia programar com aquilo. Pessoas mais velhas também tinham me contado que era preciso esperar o programa rodar e levar embora uma pilha de papel, e que às vezes era difícil achar o erro. Os erros, diziam, eram então corrigidos com um perfurador manual ou um remendo. Não vivi aquela época, mas ela deve ter sido interessante à sua maneira, então resolvi explorá-la.

Algumas observações sobre o que não é certo. A história de Dale Fisk vem de um único texto de memórias, e o caso da pilha chutada já aparece ali de segunda mão. A história de Fred Webb é a lembrança de uma só pessoa, escrita 26 anos depois. Cada lugar trabalhava com cartões perfurados do seu jeito, então suas lembranças podem ser diferentes. Se forem, conte para a gente.

Fontes:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/how-did-you-debug-a-program-made-of-cardboard/

CAPÍTULOS
00:00 Uma vírgula faltando
00:53 Como se depura papelão?
01:02 Um cartão, uma linha
01:55 O lugar no cartão fazia diferença
02:23 Tudo começava com um lápis
03:05 A mulher que reparava nas coisas
03:42 Troque a vírgula por um ponto
04:10 O erro de digitação e a sonda
04:46 Rode o programa. Bom... não
05:42 De onde vem o patch
06:11 Deixe a caixa cair
06:57 Um belo chute
07:35 O que matou o papelão?
08:33 O preço de um erro
08:50 O papelão nunca foi embora de vez
09:26 Uma pergunta para você

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Türkçe (`tr`)

```
Kartondan yapılmış bir programda hata nasıl ayıklanırdı?
```

```
1973 civarında IBM'de biri ilk bilgisayar programını yazdı. Bilgisayar programı reddetti. Bir virgül eksikti ve bunu düzeltmek yeni bir kâğıt, yeni bir karton parçası ve yeni bir bekleyiş demekti.

O tek programı, bir kod satırının bir kart olduğu, bir hatanın neredeyse bütün güne mal olabildiği ve düşen bir kutunun felaket sayıldığı bir dünyada izliyoruz. Yol boyunca: Apollo programcılarının eksik parantezlerini yakalayan kadın, bir döngüyü saçmalığa çeviren nokta, pişman olunan bir tekme ve belki de hâlâ senin terminalinde duran bir 1928 parçası.

Bir keresinde bir müzede delikli kartlar gördüm ve bunlarla nasıl olup da program yazılabildiğini merak ettim. Benden yaşlı kişiler de programın çalışması için beklemek ve bir yığın kâğıdı alıp götürmek gerektiğini, hatayı bulmanın da bazen zor olduğunu anlatmıştı. Dediklerine göre hatalar sonra el delgisiyle ya da yamayla düzeltilirmiş. O dönemi yaşamadım ama kendine göre ilginç bir dönem olsa gerek, bu yüzden araştırmaya karar verdim.

Kesin olmayan şeylere dair birkaç not. Dale Fisk'in hikâyesi tek bir anı metnine dayanıyor; tekmelenen destenin hikâyesi ise orada da ikinci elden anlatılıyor. Fred Webb'in hikâyesi tek bir kişinin 26 yıl sonra yazdığı bir anı. Delikli kartlarla her yerde aynı şekilde çalışılmıyordu, yani senin anıların farklı olabilir. Öyleyse duymak isteriz.

Kaynaklar:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/how-did-you-debug-a-program-made-of-cardboard/

BÖLÜMLER
00:00 Eksik bir virgül
00:53 Kartonda hata nasıl ayıklanır?
01:02 Bir kart, bir satır
01:55 Kartın neresinde olduğun önemliydi
02:23 Her şey kurşun kalemle başlardı
03:05 Gözünden bir şey kaçmayan kadın
03:42 Virgülü noktaya çevir
04:10 Yazım hatası ve uzay aracı
04:46 Programını çalıştır. Şey... hayır
05:42 Yama nereden geliyor
06:11 Kutuyu düşür
06:57 Okkalı bir tekme
07:35 Kartonu ne öldürdü?
08:33 Bir hatanın bedeli
08:50 Karton hiçbir zaman tamamen gitmedi
09:26 Sana bir soru

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Українська (`uk`)

```
Як налагоджували програму з картону?
```

```
Близько 1973 року в IBM з'являється чиясь перша комп'ютерна програма. Комп'ютер її відхиляє. Бракує однієї коми, а щоб це виправити, потрібні новий аркуш паперу, новий шматок картону й нове чекання.

Ми стежимо за цією однією програмою у світі, де рядок коду був карткою, помилка могла коштувати майже цілого дня, а упущена коробка була катастрофою. Дорогою: жінка, яка знаходила пропущені дужки програмістів «Аполлона», крапка, що перетворила цикл на нісенітницю, копняк, про який хтось пошкодував, і шматочок 1928 року, який, можливо, досі є у твоєму терміналі.

Якось я побачив у музеї перфокарти й замислився, як узагалі можна було на цьому програмувати. Від старших я також чув, що на запуск програми доводилося чекати, а потім нести із собою цілу купу паперу, і що знайти помилку часом було важко. Помилки, казали вони, потім виправляли ручним пробивачем або латкою. Я не застав тих часів, але вони, мабуть, були по-своєму цікавими, тож я вирішив їх дослідити.

Кілька зауваг про те, що не є певним. Історія, яку розповідає Дейл Фіск, походить з одного тексту спогадів, а розповідь про копнутий стос і там переказана з чужих слів. Історія, яку розповідає Фред Вебб, — це спогад однієї людини, записаний через 26 років. З перфокартами в різних місцях працювали по-різному, тож твої спогади можуть бути іншими. Якщо так, ми охоче їх почитаємо.

Джерела:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/how-did-you-debug-a-program-made-of-cardboard/

РОЗДІЛИ
00:00 Одна пропущена кома
00:53 Як налагоджувати картон?
01:02 Одна картка, один рядок
01:55 Важило місце на картці
02:23 Усе починалося з олівця
03:05 Жінка, яка помічала дрібниці
03:42 Заміни кому на крапку
04:10 Одруківка і космічний апарат
04:46 Запускай програму. Ну... ні
05:42 Звідки взялася латка
06:11 Упусти коробку
06:57 Добрячий копняк
07:35 Що вбило картон?
08:33 Ціна помилки
08:50 Картон так до кінця й не зник
09:26 Запитання до тебе

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Tiếng Việt (`vi`)

```
Người ta gỡ lỗi một chương trình làm bằng bìa cứng thế nào?
```

```
Khoảng năm 1973, một người ở IBM viết chương trình máy tính đầu tiên của mình. Máy tính từ chối nó. Thiếu một dấu phẩy, và để sửa thì cần một tờ giấy mới, một tấm bìa mới và thêm một lần chờ đợi.

Chúng ta theo chân chương trình đó qua một thế giới nơi mỗi dòng mã là một tấm thẻ, một lỗi có thể tốn gần cả ngày và một chiếc hộp bị rơi là thảm họa. Trên đường đi: người phụ nữ phát hiện những dấu ngoặc bị thiếu của các lập trình viên Apollo, một dấu chấm biến vòng lặp thành điều vô nghĩa, một cú đá khiến ai đó phải hối hận, và mảnh của năm 1928 có lẽ vẫn còn trong terminal của bạn.

Có lần tôi thấy thẻ đục lỗ trong một viện bảo tàng và tự hỏi làm sao người ta lại lập trình được bằng thứ đó. Những người lớn tuổi hơn cũng từng kể với tôi rằng phải chờ chương trình được chạy rồi ôm về cả chồng giấy, và đôi khi rất khó tìm ra lỗi. Họ nói rằng lỗi sau đó được sửa bằng dụng cụ đục lỗ cầm tay hoặc miếng vá. Tôi không sống qua thời ấy, nhưng hẳn nó thú vị theo cách riêng, nên tôi quyết định tìm hiểu.

Vài ghi chú về những điều chưa chắc chắn. Câu chuyện của Dale Fisk đến từ một bài hồi ký duy nhất, và chuyện chồng thẻ bị đá trong đó cũng chỉ là nghe kể lại. Câu chuyện của Fred Webb là ký ức của một người, được viết ra 26 năm sau. Mỗi nơi làm việc với thẻ đục lỗ một kiểu, nên ký ức của bạn có thể khác. Nếu vậy, hãy kể cho chúng tôi nghe.

Nguồn:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/how-did-you-debug-a-program-made-of-cardboard/

CÁC CHƯƠNG
00:00 Một dấu phẩy bị thiếu
00:53 Gỡ lỗi bìa cứng thế nào?
01:02 Một thẻ, một dòng
01:55 Vị trí trên thẻ cũng quan trọng
02:23 Mọi thứ bắt đầu bằng bút chì
03:05 Người phụ nữ tinh ý
03:42 Đổi dấu phẩy thành dấu chấm
04:10 Lỗi gõ và con tàu vũ trụ
04:46 Chạy chương trình đi. À... không
05:42 Bản vá ra đời từ đâu
06:11 Đánh rơi cái hộp
06:57 Một cú đá thật mạnh
07:35 Cái gì đã khai tử bìa cứng?
08:33 Cái giá của một lỗi
08:50 Bìa cứng chưa bao giờ biến mất hẳn
09:26 Câu hỏi cho bạn

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Čeština (`cs`)

```
Jak se ladil program z kartonu?
```

```
Kolem roku 1973 vzniká v IBM něčí první počítačový program. Počítač ho odmítne. Chybí v něm jedna čárka a oprava znamená nový list papíru, nový kousek kartonu a další čekání.

Sledujeme ten jeden program světem, kde byl řádek kódu štítek, chyba mohla stát skoro celý den a upuštěná krabice byla katastrofa. Cestou potkáme ženu, která nacházela chybějící závorky programátorů Apolla, tečku, která udělala z cyklu nesmysl, kopanec, kterého někdo litoval, a kousek roku 1928, který možná pořád máš v terminálu.

V jednom muzeu jsem viděl děrné štítky a přemýšlel jsem, jak se na tomhle proboha programovalo. Od starších jsem taky slyšel, že si člověk na spuštění programu musel počkat a odnést si hromadu papíru a že přijít na chybu bylo někdy složité. Chyby se prý pak řešily kleštičkami nebo záplatou. Tyhle časy jsem nezažil, ale musely být svým způsobem zajímavé, proto jsem se rozhodl je prozkoumat.

Pár poznámek k tomu, co jisté není. Příběh, který vypráví Dale Fisk, pochází z jedněch pamětí a historka o nakopnutém balíčku je i v nich z druhé ruky. Příběh, který vypráví Fred Webb, je vzpomínka jednoho člověka, zapsaná po 26 letech. S děrnými štítky se na různých místech pracovalo různě, takže tvoje vzpomínky můžou být jiné. Jestli jsou, rádi si je přečteme.

Zdroje:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/how-did-you-debug-a-program-made-of-cardboard/

KAPITOLY
00:00 Jedna chybějící čárka
00:53 Jak se ladí karton?
01:02 Jeden štítek, jeden řádek
01:55 Záleželo i na místě na štítku
02:23 Začínalo se tužkou
03:05 Žena, která si všímala věcí
03:42 Změň čárku na tečku
04:10 Překlep a kosmická sonda
04:46 Teď program spusť. No... ne
05:42 Odkud pochází záplata
06:11 Upusť krabici
06:57 Pořádný kopanec
07:35 Co zabilo karton?
08:33 Kolik stojí chyba
08:50 Karton nikdy úplně nezmizel
09:26 Otázka pro tebe

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Español (`es`)

```
¿Cómo se depuraba un programa hecho de cartón?
```

```
Hacia 1973, alguien en IBM escribió su primer programa informático. El ordenador lo rechazó. Faltaba una coma, y corregirlo exigía una hoja de papel nueva, un trozo de cartulina nuevo y otra espera.

Seguimos ese programa por un mundo en el que una línea de código era una tarjeta, un error podía costar casi todo el día y una caja caída era un desastre. Por el camino: la mujer que encontraba los paréntesis que olvidaban los programadores del Apolo, un punto que convirtió un bucle en un disparate, una patada de la que alguien se arrepintió y el trozo de 1928 que quizá siga en tu terminal.

Una vez vi tarjetas perforadas en un museo y me pregunté cómo demonios se había podido programar con ellas. Gente mayor que yo también me había contado que había que esperar a que se ejecutara el programa y llevarse un montón de papel, y que a veces costaba encontrar el error. Los errores, decían, se arreglaban luego con una perforadora manual o con un parche. No viví aquella época, pero a su manera tuvo que ser interesante, así que decidí explorarla.

Algunas notas sobre lo que no es seguro. La historia de Dale Fisk procede de un único texto de memorias, y la anécdota de la patada al mazo de tarjetas ya le llegó a Fisk de segunda mano. La historia de Fred Webb es el recuerdo de una sola persona, escrito 26 años después. En cada sitio se trabajaba con las tarjetas perforadas a su manera, así que tus recuerdos pueden ser distintos. Si lo son, nos encantará leerlos.

Fuentes:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/how-did-you-debug-a-program-made-of-cardboard/

CAPÍTULOS
00:00 Falta una coma
00:53 ¿Cómo se depura el cartón?
01:02 Una tarjeta, una línea
01:55 En qué parte de la tarjeta estabas
02:23 Todo empezaba con un lápiz
03:05 La mujer que se fijaba en las cosas
03:42 Cambia una coma por un punto
04:10 La errata y la nave espacial
04:46 Ejecuta tu programa. Bueno... no
05:42 De dónde viene el parche
06:11 Si se te cae la caja
06:57 Una buena patada
07:35 ¿Qué acabó con el cartón?
08:33 Lo que cuesta un error
08:50 El cartón nunca se fue del todo
09:26 Una pregunta para ti

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

---

## Svenska (`sv`)

```
Hur felsökte man ett program av kartong?
```

```
Omkring 1973 skrev någon på IBM sitt första datorprogram. Datorn vägrade ta emot det. Det saknades ett kommatecken, och för att rätta det krävdes ett nytt papper, en ny bit kartong och ny väntan.

Vi följer det där enda programmet genom en värld där en kodrad var ett kort, ett fel kunde kosta nästan hela dagen och en tappad låda var en katastrof. På vägen: kvinnan som hittade Apolloprogrammerarnas saknade parenteser, en punkt som gjorde en loop till nonsens, en spark som någon ångrade och den bit av 1928 som kanske fortfarande finns i din terminal.

En gång såg jag hålkort på ett museum och undrade hur i all världen man hade programmerat med dem. Äldre personer hade också berättat för mig att man fick vänta på att programmet skulle köras och bära därifrån en hög med papper, och att det ibland var svårt att hitta felet. Felen, sa de, rättades sedan med en handstans eller en lapp. Själv upplevde jag aldrig den tiden, men den måste ha varit intressant på sitt sätt, så jag bestämde mig för att utforska den.

Några anmärkningar om det som inte är säkert. Dale Fisks berättelse kommer från en enda memoartext, och historien om kortbunten som fick en spark återges i andra hand även där. Fred Webbs berättelse är en enda persons minne, nedskrivet 26 år senare. Man arbetade på olika sätt med hålkort på olika ställen, så dina egna minnen kan se annorlunda ut. Berätta gärna om dem i så fall.

Källor:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/how-did-you-debug-a-program-made-of-cardboard/

KAPITEL
00:00 Ett kommatecken som saknas
00:53 Hur felsöker man kartong?
01:02 Ett kort, en rad
01:55 Var på kortet man var
02:23 Det började med en blyertspenna
03:05 Kvinnan som lade märke till saker
03:42 Byt ett kommatecken mot en punkt
04:10 Skrivfelet och rymdsonden
04:46 Kör programmet. Tja... nej
05:42 Var patchen kommer ifrån
06:11 Tappa lådan
06:57 En rejäl spark
07:35 Vad tog död på kartongen?
08:33 Vad ett misstag kostar
08:50 Kartongen försvann aldrig riktigt
09:26 En fråga till dig

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```
