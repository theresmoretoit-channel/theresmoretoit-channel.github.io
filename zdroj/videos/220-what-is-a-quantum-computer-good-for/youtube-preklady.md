# Lokalizace — 220 „What Is a Quantum Computer Actually Good For?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.

## Co se NEPŘEKLÁDÁ

- **časy kapitol** (z `work/timing.json`), názvy kapitol se překládají;
- **zdroje** (názvy prací a popisky u nich) a **IMAGE CREDITS**;
- **odstavec o titulcích a americké stopě** je doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** doplní `tools/odkaz_web.py`;
- tagy.

Výrazy (krabice, sloupce, shluk, vzorec) a Feynmanův citát jsou podle scénářů.

---

## Suomi (`fi`)

```
Mihin kvanttitietokoneesta on oikeasti hyötyä?
```

```
Kuvittele, että kotiisi ilmestyy huomenna kvanttitietokone, paras, jonka kukaan osaa rakentaa. Sähköpostisi ei aukea yhtään nopeammin, ja pelisi toimivat huonommin. Mihin siitä sitten on oikeasti hyötyä?

Olet varmaan kuullut, että se on supernopea tietokone, joka kokeilee kaikkia vastauksia yhtä aikaa. Väitteen molemmat puolet johtavat harhaan. Neljä laatikkoa ja yksi palkinto riittävät näyttämään, mitä oikeasti tapahtuu: väärät vastaukset kumoavat toisensa kuin aallot. Osaamme tehdä sen vain muutamissa ongelmissa. Matkan varrella: laskelma, jossa kvanttitietokoneelta kuluisi 880 vuotta päästä johtoon, Richard Feynmanin huomautus, pikkuruinen atomirypäs, josta tuli vakiotesti, ja kilpailu, jota tavalliset tietokoneet eivät suostu häviämään.

Minua yksinkertaisesti kiinnosti, mitä kvanttitietokoneet osaavat ja voiko niillä pelata. Sitten kuulin, että niiden pitäisi pystyä murtamaan salauksia paljon nopeammin. Siihen oli pakko perehtyä.

Kolme huomautusta epävarmoista asioista. 320 päivää ja 880 vuotta ovat arvioita vuodelta 2021, ja ne koskevat yhtä tiettyä ongelmaa. Useat uusimmista tuloksista ovat vertaisarvioimattomia käsikirjoituksia tai yritysten omia väitteitä, ja ne muuttuvat nopeasti: tämä oli tilanne joulukuussa 2026. Ja arviot siitä, kuinka monta kubittia vakavasti otettava kemia vaatisi, eroavat yhä paljon toisistaan.

Lähteet:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/what-is-a-quantum-computer-good-for/

LUVUT
00:00 Sähköposti ei aukea nopeammin
00:44 Neljä laatikkoa ja palkinto
01:18 Pylväät, jotka voivat osoittaa alaspäin
02:15 Mitä kone ei tehnyt
02:47 Nyt miljoona laatikkoa
03:31 Piilevä kuvio
04:02 ”Luonto ei ole klassinen, hitto vie”
04:47 Suuri toivo
05:24 Vakiotesti
05:53 Sitten tavalliset tietokoneet kirivät kiinni
06:38 Todellinen vastustaja
07:38 Miksei rakenneta isompaa?
08:25 Lyhyt lista
08:45 Mikroskooppi, ei silmälasit
09:05 Kysymys sinulle

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Français (`fr`)

```
À quoi sert vraiment un ordinateur quantique ?
```

```
Imagine qu'un ordinateur quantique débarque chez toi demain, le meilleur qu'on sache construire. Tes e-mails ne s'ouvriront pas plus vite, et tes jeux tourneront moins bien. Alors, à quoi sert-il vraiment ?

On t'a sûrement dit que c'est un ordinateur ultra-rapide qui essaie toutes les réponses à la fois. Les deux moitiés de cette phrase sont trompeuses. Quatre boîtes et un lot à gagner suffisent pour montrer ce qui se passe vraiment : les mauvaises réponses s'annulent, comme des ondes. Et on ne sait le faire que pour une courte liste de problèmes. En chemin : un calcul où il faudrait 880 ans pour passer devant, une remarque de Richard Feynman, un minuscule amas d'atomes devenu le test de référence, et une course que les ordinateurs ordinaires refusent de perdre.

J'étais simplement curieux de savoir ce que les ordinateurs quantiques savent faire, et si on peut y jouer à des jeux vidéo. Puis j'ai entendu dire qu'ils devraient pouvoir casser des chiffrements beaucoup plus vite. Il fallait donc que j'aille voir ça de plus près.

Trois précisions sur ce qui n'est pas certain. Les 320 jours et les 880 ans sont des estimations de 2021, pour un problème précis. Plusieurs des résultats les plus récents sont des prépublications ou des affirmations d'entreprises, et ils changent vite : voici où on en était en décembre 2026. Enfin, les estimations du nombre de qubits nécessaires pour de la chimie sérieuse varient encore beaucoup.

Sources :
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/what-is-a-quantum-computer-good-for/

CHAPITRES
00:00 Tes e-mails ne s'ouvriront pas plus vite
00:44 Quatre boîtes et un lot
01:18 Des barres qui peuvent pointer vers le bas
02:15 Ce que l'ordinateur n'a pas fait
02:47 Et maintenant, un million de boîtes
03:31 Un motif caché
04:02 « La nature n'est pas classique, bon sang »
04:47 Le grand espoir
05:24 Le test de référence
05:53 Puis les ordinateurs ordinaires ont rattrapé leur retard
06:38 Le véritable adversaire
07:38 Pourquoi ne pas en construire un plus grand ?
08:25 Une liste courte
08:45 Un microscope, pas des lunettes
09:05 Une question pour toi

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Bahasa Indonesia (`id`)

```
Komputer Kuantum Sebenarnya Berguna untuk Apa?
```

```
Bayangkan besok di rumahmu tiba-tiba ada komputer kuantum, yang terbaik yang bisa dibuat manusia. Emailmu tidak akan terbuka lebih cepat, dan game-mu malah berjalan lebih buruk. Jadi, sebenarnya ia berguna untuk apa?

Kamu mungkin pernah dengar bahwa ini komputer supercepat yang mencoba semua jawaban sekaligus. Kedua bagian kalimat itu menyesatkan. Empat kotak dan satu hadiah sudah cukup untuk menunjukkan apa yang sebenarnya terjadi: jawaban yang salah saling meniadakan, seperti gelombang. Dan kita baru tahu caranya untuk segelintir masalah. Di sepanjang video ini: perhitungan yang butuh 880 tahun untuk bisa unggul, ucapan Richard Feynman, gugus atom mungil yang menjadi tes standar, dan perlombaan di mana komputer biasa terus menolak kalah.

Aku cuma penasaran apa yang bisa dilakukan komputer kuantum, dan apakah bisa dipakai main game. Lalu aku dengar, katanya komputer ini bisa membobol enkripsi jauh lebih cepat. Jadi aku harus mencari tahu.

Tiga catatan tentang hal yang belum pasti. Angka 320 hari dan 880 tahun adalah perkiraan dari 2021, untuk satu masalah tertentu. Beberapa hasil terbaru masih berupa pracetak atau klaim perusahaan, dan cepat berubah: inilah keadaannya pada Desember 2026. Dan perkiraan jumlah qubit yang dibutuhkan untuk kimia yang serius masih sangat beragam.

Sumber:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/what-is-a-quantum-computer-good-for/

BAB
00:00 Emailmu tidak akan terbuka lebih cepat
00:44 Empat kotak dan satu hadiah
01:18 Batang yang bisa mengarah ke bawah
02:15 Apa yang tidak ia lakukan
02:47 Sekarang satu juta kotak
03:31 Pola tersembunyi
04:02 “Alam itu tidak klasik, sialan”
04:47 Harapan besar
05:24 Tes standar
05:53 Lalu komputer biasa menyusul
06:38 Lawan yang sesungguhnya
07:38 Kenapa tidak bikin yang lebih besar?
08:25 Daftarnya pendek
08:45 Mikroskop, bukan kacamata
09:05 Pertanyaan untukmu

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Italiano (`it`)

```
A che cosa serve davvero un computer quantistico?
```

```
Immagina che domani a casa tua compaia un computer quantistico, il migliore che oggi si sappia costruire. Non ti aprirà le e-mail più in fretta, e i tuoi giochi gireranno peggio. Allora a che cosa serve davvero?

Avrai sentito dire che è un computer superveloce che prova tutte le risposte insieme. Entrambe le metà della frase sono fuorvianti. Quattro scatole e un premio bastano per mostrare che cosa succede davvero: le risposte sbagliate si annullano, come onde. E sappiamo farlo solo per un breve elenco di problemi. Lungo la strada: un calcolo in cui servirebbero 880 anni per passare in vantaggio, un'osservazione di Richard Feynman, un minuscolo gruppo di atomi diventato il test di riferimento e una gara che i computer normali si rifiutano di perdere.

Ero semplicemente curioso di sapere che cosa sanno fare i computer quantistici e se ci si può giocare ai videogiochi. Poi ho sentito dire che dovrebbero riuscire a violare i codici cifrati molto più in fretta. Così ho dovuto approfondire.

Tre precisazioni su ciò che non è certo. I 320 giorni e gli 880 anni sono stime del 2021, per un problema specifico. Diversi dei risultati più recenti sono preprint o dichiarazioni di aziende, e cambiano in fretta: questa era la situazione a dicembre 2026. E le stime su quanti qubit servirebbero per fare chimica sul serio sono ancora molto diverse tra loro.

Fonti:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/what-is-a-quantum-computer-good-for/

CAPITOLI
00:00 Non ti aprirà le e-mail più in fretta
00:44 Quattro scatole e un premio
01:18 Barre che possono puntare verso il basso
02:15 Che cosa non ha fatto
02:47 Adesso un milione di scatole
03:31 Uno schema nascosto
04:02 «La natura non è classica, accidenti»
04:47 La grande speranza
05:24 Il test di riferimento
05:53 Poi i computer normali hanno recuperato
06:38 Il vero avversario
07:38 Perché non costruirne uno più grande?
08:25 Un elenco breve
08:45 Un microscopio, non un paio di occhiali
09:05 Una domanda per te

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Deutsch (`de`)

```
Wozu ist ein Quantencomputer wirklich gut?
```

```
Stell dir vor, morgen steht ein Quantencomputer bei dir zu Hause, der beste, den überhaupt jemand bauen kann. Deine E-Mails öffnen sich kein bisschen schneller, und deine Spiele laufen schlechter. Wozu ist er dann wirklich gut?

Du hast bestimmt schon gehört, dass er ein superschneller Computer ist, der alle Antworten gleichzeitig ausprobiert. Beide Hälften davon führen in die Irre. Vier Kisten und ein Gewinn reichen, um zu zeigen, was wirklich passiert: Die falschen Antworten löschen sich gegenseitig aus, wie Wellen. Und das können wir nur für eine kurze Liste von Problemen. Unterwegs: eine Berechnung, bei der es 880 Jahre dauern würde, in Führung zu gehen, eine Bemerkung von Richard Feynman, ein winziger Cluster aus Atomen, der zum Standardtest wurde, und ein Rennen, das gewöhnliche Computer einfach nicht verlieren wollen.

Mich hat einfach interessiert, was Quantencomputer können und ob man darauf zocken kann. Dann habe ich gehört, dass sie Verschlüsselungen viel schneller knacken können sollen. Also musste ich mir das genauer ansehen.

Drei Hinweise zu dem, was nicht sicher ist. Die 320 Tage und die 880 Jahre sind Schätzungen von 2021 für ein bestimmtes Problem. Mehrere der neuesten Ergebnisse sind Vorabveröffentlichungen oder Angaben von Unternehmen, und sie ändern sich schnell: Das hier ist der Stand vom Dezember 2026. Und die Schätzungen, wie viele Qubits ernsthafte Chemie bräuchte, gehen noch weit auseinander.

Quellen:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/what-is-a-quantum-computer-good-for/

KAPITEL
00:00 Deine E-Mails öffnen sich nicht schneller
00:44 Vier Kisten und ein Gewinn
01:18 Balken, die nach unten zeigen können
02:15 Was der Computer nicht getan hat
02:47 Jetzt eine Million Kisten
03:31 Ein verstecktes Muster
04:02 „Die Natur ist nicht klassisch, verdammt“
04:47 Die große Hoffnung
05:24 Der Standardtest
05:53 Dann holten gewöhnliche Computer auf
06:38 Der wahre Gegner
07:38 Warum baut man keinen größeren?
08:25 Eine kurze Liste
08:45 Ein Mikroskop, keine Brille
09:05 Eine Frage an dich

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Polski (`pl`)

```
Do czego tak naprawdę przydaje się komputer kwantowy?
```

```
Wyobraź sobie, że jutro w twoim domu zjawi się komputer kwantowy, najlepszy, jaki ktokolwiek umie zbudować. Poczta nie otworzy się szybciej, a gry będą działać gorzej. Do czego więc tak naprawdę się przydaje?

Pewnie nieraz obiło ci się o uszy, że to superszybki komputer, który sprawdza wszystkie odpowiedzi naraz. Obie połowy tego zdania wprowadzają w błąd. Cztery pudełka i jedna nagroda wystarczą, żeby pokazać, co dzieje się naprawdę: błędne odpowiedzi wygaszają się wzajemnie, jak fale. A umiemy to zrobić tylko dla krótkiej listy problemów. Po drodze: obliczenie, w którym na wyjście na prowadzenie trzeba by czekać 880 lat, uwaga Richarda Feynmana, maleńkie skupisko atomów, które stało się standardowym testem, i wyścig, którego zwykłe komputery wciąż uparcie nie chcą przegrać.

Po prostu ciekawiło mnie, co potrafią komputery kwantowe i czy da się na nich grać. Potem usłyszałem, że mają być w stanie znacznie szybciej łamać szyfry. Musiałem więc się temu przyjrzeć.

Trzy uwagi o tym, co nie jest pewne. 320 dni i 880 lat to szacunki z 2021 roku dla jednego konkretnego problemu. Kilka najnowszych wyników to preprinty albo deklaracje firm i szybko się zmieniają: taki był stan w grudniu 2026 roku. A szacunki, ilu kubitów wymagałaby poważna chemia, wciąż bardzo się różnią.

Źródła:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/what-is-a-quantum-computer-good-for/

ROZDZIAŁY
00:00 Poczta nie otworzy się szybciej
00:44 Cztery pudełka i nagroda
01:18 Słupki, które mogą być skierowane w dół
02:15 Czego komputer nie zrobił
02:47 Teraz milion pudełek
03:31 Ukryty wzorzec
04:02 „Natura nie jest klasyczna, do cholery”
04:47 Wielka nadzieja
05:24 Standardowy test
05:53 Potem zwykłe komputery nadrobiły straty
06:38 Prawdziwy przeciwnik
07:38 Czemu nie zbudować większego?
08:25 Krótka lista
08:45 Mikroskop, nie okulary
09:05 Pytanie do ciebie

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Português (Brasil) (`pt-BR`)

```
Para que serve de fato um computador quântico?
```

```
Imagine que amanhã apareça um computador quântico na sua casa, o melhor que se sabe construir hoje. Seu e-mail não vai abrir mais rápido, e seus jogos vão rodar pior. Então, para que ele serve de fato?

Você já deve ter ouvido que ele é um computador super-rápido que testa todas as respostas ao mesmo tempo. As duas metades dessa frase enganam. Quatro caixas e um prêmio bastam para mostrar o que acontece de verdade: as respostas erradas se cancelam, como ondas. E só sabemos fazer isso para uma lista curta de problemas. Pelo caminho: um cálculo em que seriam necessários 880 anos para passar à frente, um comentário de Richard Feynman, um minúsculo aglomerado de átomos que virou o teste padrão e uma corrida que os computadores comuns se recusam a perder.

Eu simplesmente tinha curiosidade de saber o que os computadores quânticos conseguem fazer e se dá para jogar neles. Depois ouvi dizer que eles conseguiriam quebrar criptografia muito mais rápido. Aí tive que ir atrás disso.

Três observações sobre o que ainda é incerto. Os 320 dias e os 880 anos são estimativas de 2021, para um problema específico. Vários dos resultados mais recentes são preprints ou afirmações de empresas, e mudam rápido: esta era a situação em dezembro de 2026. E as estimativas de quantos qubits seriam necessários para química de verdade ainda variam muito.

Fontes:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/what-is-a-quantum-computer-good-for/

CAPÍTULOS
00:00 Seu e-mail não vai abrir mais rápido
00:44 Quatro caixas e um prêmio
01:18 Barras que podem apontar para baixo
02:15 O que ele não fez
02:47 Agora, um milhão de caixas
03:31 Um padrão escondido
04:02 “A natureza não é clássica, droga”
04:47 A grande esperança
05:24 O teste padrão
05:53 Aí os computadores comuns recuperaram o atraso
06:38 O verdadeiro adversário
07:38 Por que não construir um maior?
08:25 Uma lista curta
08:45 Um microscópio, não óculos
09:05 Uma pergunta para você

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Türkçe (`tr`)

```
Kuantum Bilgisayarı Gerçekte Ne İşe Yarar?
```

```
Diyelim ki yarın evine bir kuantum bilgisayarı geldi, hem de yapılabilenlerin en iyisi. E-postan daha hızlı açılmayacak, oyunların da daha kötü çalışacak. Peki gerçekte ne işe yarar?

Büyük ihtimalle onun bütün cevapları aynı anda deneyen süper hızlı bir bilgisayar olduğunu duymuşsundur. Bu cümlenin iki yarısı da yanıltıcı. Gerçekte ne olduğunu göstermeye dört kutu ve bir ödül yeter: Yanlış cevaplar, dalgalar gibi birbirini götürür. Bunu yalnızca kısa bir problem listesi için yapabiliyoruz. Yol boyunca: öne geçmenin 880 yıl süreceği bir hesap, Richard Feynman'ın bir sözü, standart test hâline gelen küçücük bir atom kümesi ve sıradan bilgisayarların bir türlü kaybetmeye yanaşmadığı bir yarış.

Kuantum bilgisayarlarının neler yapabildiğini ve üzerlerinde oyun oynanıp oynanamayacağını merak ediyordum, hepsi bu. Sonra şifrelemeyi çok daha hızlı kırabileceklerini duydum. Ben de bunu araştırmak zorunda kaldım.

Kesin olmayan şeyler hakkında üç not. 320 gün ve 880 yıl, belirli bir problem için 2021'de yapılmış tahminler. En yeni sonuçların birkaçı ön baskı ya da şirket iddiası ve hızla değişiyor: Aralık 2026'da durum buydu. Ciddi kimya için kaç kübit gerektiğine dair tahminler de hâlâ birbirinden çok farklı.

Kaynaklar:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/what-is-a-quantum-computer-good-for/

BÖLÜMLER
00:00 E-postan daha hızlı açılmayacak
00:44 Dört kutu ve bir ödül
01:18 Aşağıyı gösterebilen çubuklar
02:15 Neyi yapmadı?
02:47 Şimdi bir milyon kutu
03:31 Gizli bir örüntü
04:02 “Doğa klasik değil, kahretsin”
04:47 Büyük umut
05:24 Standart test
05:53 Sonra sıradan bilgisayarlar yetişti
06:38 Asıl rakip
07:38 Neden daha büyüğünü yapmıyoruz?
08:25 Kısa bir liste
08:45 Gözlük değil, mikroskop
09:05 Sana bir soru

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Українська (`uk`)

```
Яка насправді користь від квантового комп'ютера?
```

```
Уяви, що завтра в тебе вдома з'являється квантовий комп'ютер, найкращий, який тільки вміють збудувати. Пошта не відкриватиметься швидше, а ігри працюватимуть гірше. То яка ж від нього насправді користь?

Тобі, мабуть, доводилося чути, що це надшвидкий комп'ютер, який перебирає всі відповіді одразу. Обидві половини цієї фрази вводять в оману. Чотирьох коробок і одного призу досить, щоб показати, що відбувається насправді: хибні відповіді гасять одна одну, як хвилі. І ми вміємо це лише для короткого списку задач. Дорогою: обчислення, у якому на те, щоб вирватися вперед, знадобилося б 880 років, зауваження Річарда Фейнмана, крихітне скупчення атомів, що стало стандартним тестом, і перегони, які звичайні комп'ютери ніяк не хочуть програвати.

Мені просто було цікаво, що вміють квантові комп'ютери і чи можна на них грати в ігри. Потім я почув, що вони мали б уміти зламувати шифри набагато швидше. Тож довелося в цьому розібратися.

Три примітки про те, у чому немає певності. 320 днів і 880 років — це оцінки 2021 року для однієї конкретної задачі. Кілька найновіших результатів — це препринти або заяви компаній, і вони швидко змінюються: таким був стан справ у грудні 2026 року. А оцінки того, скільки кубітів потребувала б серйозна хімія, досі дуже різняться.

Джерела:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/what-is-a-quantum-computer-good-for/

РОЗДІЛИ
00:00 Пошта не відкриватиметься швидше
00:44 Чотири коробки й приз
01:18 Стовпчики, що можуть бути спрямовані вниз
02:15 Чого комп'ютер не зробив
02:47 Тепер мільйон коробок
03:31 Прихована закономірність
04:02 «Природа не класична, чорт забирай»
04:47 Велика надія
05:24 Стандартний тест
05:53 А потім звичайні комп'ютери наздогнали
06:38 Справжній суперник
07:38 Чому б не збудувати більший?
08:25 Короткий список
08:45 Мікроскоп, а не окуляри
09:05 Запитання до тебе

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Tiếng Việt (`vi`)

```
Máy tính lượng tử thực ra có ích cho việc gì?
```

```
Giả sử ngày mai, ở nhà bạn bỗng có một máy tính lượng tử, chiếc tốt nhất mà con người biết chế tạo. Email của bạn không mở nhanh hơn, còn game thì chạy tệ hơn. Vậy thực ra nó có ích cho việc gì?

Có lẽ bạn từng nghe rằng đó là một máy tính siêu nhanh, thử mọi đáp án cùng một lúc. Cả hai vế của câu đó đều gây hiểu lầm. Chỉ cần bốn chiếc hộp và một phần thưởng là đủ để thấy điều thực sự xảy ra: các đáp án sai triệt tiêu nhau, giống như sóng. Và ta mới chỉ biết làm vậy với một danh sách ngắn các bài toán. Trong video còn có: một phép tính cần đến 880 năm mới vượt lên dẫn trước, một câu nói của Richard Feynman, một cụm nguyên tử tí hon trở thành bài kiểm tra chuẩn, và một cuộc đua mà máy tính thông thường nhất quyết không chịu thua.

Đơn giản là tôi tò mò máy tính lượng tử làm được gì, và có chơi game trên đó được không. Rồi tôi nghe nói chúng có thể phá mã nhanh hơn nhiều. Thế là tôi phải tìm hiểu.

Ba lưu ý về những điều chưa chắc chắn. 320 ngày và 880 năm là ước tính từ năm 2021, cho một bài toán cụ thể. Một số kết quả mới nhất là bản thảo chưa bình duyệt hoặc tuyên bố của công ty, và chúng thay đổi rất nhanh: đây là tình hình vào tháng 12 năm 2026. Còn các ước tính về số qubit cần cho hóa học thực thụ thì vẫn rất khác nhau.

Nguồn:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/what-is-a-quantum-computer-good-for/

CÁC CHƯƠNG
00:00 Email không mở nhanh hơn
00:44 Bốn chiếc hộp và một phần thưởng
01:18 Những cột có thể chĩa xuống dưới
02:15 Điều nó không làm
02:47 Giờ là một triệu chiếc hộp
03:31 Một quy luật ẩn
04:02 “Tự nhiên đâu có cổ điển, chết tiệt”
04:47 Niềm hy vọng lớn
05:24 Bài kiểm tra chuẩn
05:53 Rồi máy tính thông thường bắt kịp
06:38 Đối thủ thực sự
07:38 Sao không chế tạo máy lớn hơn?
08:25 Nói thật, danh sách khá ngắn
08:45 Kính hiển vi, không phải kính đeo mắt
09:05 Câu hỏi dành cho bạn

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Čeština (`cs`)

```
K čemu je doopravdy dobrý kvantový počítač?
```

```
Představ si, že se u tebe doma zítra objeví kvantový počítač, ten nejlepší, jaký dnes umíme postavit. E-mail se ti neotevře rychleji a hry na něm poběží hůř. K čemu je tedy doopravdy dobrý?

Asi se k tobě doneslo, že je to superrychlý počítač, který zkouší všechny odpovědi naráz. Obě půlky té věty jsou zavádějící. Čtyři krabice a jedna výhra stačí na to, aby bylo vidět, co se děje doopravdy: špatné odpovědi se vyruší, jako vlny. A to umíme jen u pár druhů úloh. Cestou potkáš výpočet, u kterého by trvalo 880 let, než by se kvantový počítač dostal do vedení, poznámku Richarda Feynmana, maličký shluk atomů, ze kterého se stal standardní test, a závod, který obyčejné počítače ne a ne prohrát.

Jednoduše mě zajímalo, co kvantové počítače umí a jestli se na tom dá pařit. Dál jsem slyšel, že by to mělo umět mnohem rychleji louskat šifry. Tak jsem se na to musel podívat.

Tři poznámky k tomu, co není jisté. 320 dní a 880 let jsou odhady z roku 2021 pro jednu konkrétní úlohu. Některé z nejnovějších výsledků jsou preprinty nebo tvrzení firem a rychle se mění: takhle to vypadalo v prosinci 2026. A odhady, kolik qubitů by potřebovala opravdová chemie, se pořád hodně liší.

Zdroje:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/what-is-a-quantum-computer-good-for/

KAPITOLY
00:00 E-mail se ti neotevře rychleji
00:44 Čtyři krabice a výhra
01:18 Sloupce, které můžou mířit dolů
02:15 Co počítač neudělal
02:47 A teď milion krabic
03:31 Skrytý vzorec
04:02 „Příroda není klasická, sakra“
04:47 Velká naděje
05:24 Standardní test
05:53 Pak to obyčejné počítače dohnaly
06:38 Skutečný soupeř
07:38 Proč nepostavit větší?
08:25 Poctivý seznam
08:45 Mikroskop, ne brýle
09:05 Otázka pro tebe

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Español (`es`)

```
¿Para qué sirve en realidad un ordenador cuántico?
```

```
Imagina que mañana aparece en tu casa un ordenador cuántico, el mejor que hoy se sabe construir. El correo no se te abrirá más rápido y tus juegos irán peor. Entonces, ¿para qué sirve en realidad?

Seguro que has oído que es un ordenador superrápido que prueba todas las respuestas a la vez. Las dos mitades de esa frase engañan. Cuatro cajas y un premio bastan para ver lo que ocurre de verdad: las respuestas incorrectas se anulan, como las ondas. Y solo sabemos hacerlo con una lista corta de problemas. Por el camino: un cálculo en el que harían falta 880 años para tomar la delantera, un comentario de Richard Feynman, un diminuto cúmulo de átomos que se convirtió en la prueba de referencia y una carrera que los ordenadores normales se niegan a perder.

Simplemente tenía curiosidad por saber qué pueden hacer los ordenadores cuánticos y si se puede jugar a videojuegos en ellos. Luego oí que deberían poder romper cifrados mucho más rápido. Así que tuve que investigarlo.

Tres notas sobre lo que no es seguro. Los 320 días y los 880 años son estimaciones de 2021 para un problema concreto. Varios de los resultados más recientes son prepublicaciones o afirmaciones de empresas, y cambian deprisa: así estaban las cosas en diciembre de 2026. Y las estimaciones de cuántos cúbits harían falta para hacer química en serio siguen variando mucho.

Fuentes:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/what-is-a-quantum-computer-good-for/

CAPÍTULOS
00:00 El correo no se te abrirá más rápido
00:44 Cuatro cajas y un premio
01:18 Barras que pueden apuntar hacia abajo
02:15 Lo que no hizo
02:47 Ahora, un millón de cajas
03:31 Un patrón escondido
04:02 «La naturaleza no es clásica, maldita sea»
04:47 La gran esperanza
05:24 La prueba de referencia
05:53 Y los ordenadores normales lo alcanzaron
06:38 El verdadero rival
07:38 ¿Por qué no construir uno más grande?
08:25 Una lista corta
08:45 Un microscopio, no unas gafas
09:05 Una pregunta para ti

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```

---

## Svenska (`sv`)

```
Vad är en kvantdator egentligen bra till?
```

```
Tänk dig att det i morgon står en kvantdator hemma hos dig, den bästa som någon kan bygga. Din mejl öppnas inte snabbare, och dina spel går sämre. Så vad är den egentligen bra till?

Du har säkert hört att det är en supersnabb dator som provar alla svar på en gång. Båda halvorna av det är missvisande. Fyra lådor och en vinst räcker för att visa vad som verkligen händer: de felaktiga svaren tar ut varandra, som vågor. Och det kan vi bara göra för en kort lista med problem. På vägen: en beräkning där det skulle ta 880 år att ta ledningen, en kommentar av Richard Feynman, ett pyttelitet atomkluster som blev standardtestet och en kapplöpning som vanliga datorer vägrar att förlora.

Jag var helt enkelt nyfiken på vad kvantdatorer kan och om det går att spela spel på dem. Sedan hörde jag att de ska kunna knäcka koder mycket snabbare. Så jag var tvungen att ta reda på mer.

Tre anmärkningar om det som inte är säkert. De 320 dagarna och 880 åren är uppskattningar från 2021, för ett visst problem. Flera av de nyaste resultaten är förhandspublikationer eller företags egna uppgifter, och de ändras snabbt: så här såg det ut i december 2026. Och uppskattningarna av hur många kvantbitar seriös kemi skulle kräva skiljer sig fortfarande mycket åt.

Källor:
Grover, A fast quantum mechanical algorithm for database search (1996): https://arxiv.org/abs/quant-ph/9605043
Babbush et al., Focus beyond quadratic speedups (2021): https://arxiv.org/abs/2011.04149
Shor, Polynomial-Time Algorithms for Prime Factorization (1994): https://arxiv.org/abs/quant-ph/9508027
Feynman, Simulating Physics with Computers (1982): https://doi.org/10.1007/BF02650179
Reiher et al., Elucidating Reaction Mechanisms on Quantum Computers (2017): https://arxiv.org/abs/1605.03590
Li et al., the harder version of the test (2018): https://arxiv.org/abs/1809.10307
Google Quantum AI, late 2025: https://arxiv.org/abs/2511.09124
Zhai et al., the ordinary-computer result (2026): https://arxiv.org/abs/2601.04621
Garnet Chan on the cluster and both kinds of computing: https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/
UChicago News, the July 2026 announcement: https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum
Manabe, Gu and Pan, the 256-chip simulation: https://arxiv.org/abs/2608.13110
Qiu et al., the eight-chip simulation: https://arxiv.org/abs/2611.32757
Google Quantum AI, error correction below threshold (2024): https://arxiv.org/abs/2408.13687

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/what-is-a-quantum-computer-good-for/

KAPITEL
00:00 Din mejl öppnas inte snabbare
00:44 Fyra lådor och en vinst
01:18 Staplar som kan peka nedåt
02:15 Vad datorn inte gjorde
02:47 Nu en miljon lådor
03:31 Ett dolt mönster
04:02 ”Naturen är inte klassisk, för tusan”
04:47 Det stora hoppet
05:24 Standardtestet
05:53 Sedan kom vanliga datorer i kapp
06:38 Den verkliga motståndaren
07:38 Varför inte bygga en större?
08:25 En kort lista
08:45 Ett mikroskop, inte glasögon
09:05 En fråga till dig

IMAGE CREDITS
Richard Feynman, 1984 — Copyright Tamiko Thiel 1984, CC BY-SA 3.0
Synthesis Furnace Rjukan — David Aasen Sandved, CC BY-SA 3.0
Root nodule — Louisa Howard, Dartmouth Electron Microscope Facility, public domain
via Wikimedia Commons, colour and crop adjusted, captions added
Licences: creativecommons.org/licenses/by-sa/3.0
```
