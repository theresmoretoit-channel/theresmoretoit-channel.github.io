# Lokalizace — 195 „Why Does Your Language Want to Know Your Gender?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`
— **až po Codexu nad všemi překlady scénáře** (proběhl 2026-12-07 a 2026-12-12).

**Co se NEPŘEKLÁDÁ:**

- ve zdrojích **autoři a názvy děl, časopisů, slovníků a institucí** (A. Siewierska, Gender Distinctions
  in Independent Personal Pronouns, WALS Online, Oxford English Dictionary, Merriam-Webster, A. Fisher,
  A New Grammar, Interpretation Act 1850, Le Robert, C. Jortay, Gender as a linguistic battleground,
  Westminster Contemporary China blog, J. Dukaj, Perfekcyjna niedoskonałość, A. Caliskan et al., Science,
  Google, Reducing gender bias in Google Translate, Svenska Akademiens ordlista); přeložené jsou popisné
  části (*feature 44A* jako jazykovědný „rys“, *on singular "they"*, *s. 4*, *Bavarian state government,
  decision of…*, *online dictionary, entry…*, *Hungarian National Assembly, vote of…*) a data;
- **citované anglické příklady** zůstávají anglicky jako ve scénářích: „I was tired yesterday“ (i jako
  název první kapitoly), „they“, „he“, a *she* tam, kde ho scénář toho jazyka nechává anglicky (fi, id,
  tr, vi); jinde je to místní „ona / sie / elle…“ podle S38. Slova „iel“ a „hen“ zůstávají;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- v IMAGE CREDITS **autor a licence** (`Laurens R. Krol, CC BY 4.0`) a signatura rukopisu
  (`British Library, Cotton MS Vitellius A XV`); přeložený je nadpis, popis snímku („Hungarian Parliament
  Building, Budapest“), „via Wikimedia Commons“ a věta o public domain;
- ve VOICE CREDITS **názvy hlasů, autor datasetu, název datasetu včetně instituce a licence** („kasandra“,
  Ondřej Šimek, „siwis“, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0);
  přeložený je nadpis, „Czech/French phrases“, „Piper voice“, „dataset by“ a „Licence:“;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** zatím chybí — doplní ho `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Terminologie podle `script.<kód>.md`:** titul = otázka ze S65 (= S11) daného jazyka bez úvodní spojky.
Pohlaví / gender podle S01 (cs *pohlaví*, de *Geschlecht*, pl *płeć*, sv *kön*, fi *sukupuoli*, uk *стать*,
tr *cinsiyet*, vi *giới tính*, id *gender*, fr/it/es/pt-BR *genre / genere / género / gênero*), gramatický
rod podle S13 (cs *rod*, de *Genus / grammatisches Geschlecht*, sv *genus*, pl *rodzaj*, uk *рід*, fi *suku*).
Singulární *they* podle S21 (de *Singular-they*, fr/it/es/pt-BR *they singulier / singolare / singular*,
pl *„they” w liczbie pojedynczej*, uk *«they» в однині*, fi *yksikön they*, sv *singular they*, tr *tekil
“they”*, id *"they" tunggal*, vi *"they" số ít*). Slovo „you“ u hebrejštiny podle S49 (*ty, du, tu, tú,
você, sinä, sen, kamu, bạn, ти*). AI asistent podle S47b. Registr jako ve scénářích (cs *ty*, de *du*,
sv *du*, pl *ty*, es *tú*, pt-BR *você*, fr/it *tu*, id *kamu*, vi *bạn*, tr *sen*, uk *ти*, fi *sinä*);
oslovení diváka **bez rodu** (cs „bez volby neřekneš“, ne „aniž by sis vybral“). Popis neprozrazuje
odpověď (historie), stejně jako anglický: jen vyjmenuje zastávky.

---

## Suomi (`fi`)

```
Miksi kielesi haluaa tietää sukupuolesi?
```

```
Englanniksi ”I was tired yesterday” ei kerro sinusta mitään. Tšekiksi lausetta ei voi sanoa tekemättä valintaa: mies sanoo yhden asian, nainen toisen. Miksi siis jotkin kielet haluavat tietää sukupuolesi ja toiset eivät kysy sitä koskaan?

Video tarkastelee, mihin kielet oikeastaan sijoittavat suvun: yhteen ainoaan pronominiin (englanti), substantiiveihin (saksa), vain kirjoitukseen (ranska ja kiina), lähes jokaiseen lauseeseen (tšekki ja puola), sanaan ”sinä” (heprea) tai ei mihinkään (suomi, unkari, turkki). Matkan varrella: miten englanti menetti kieliopilliset sukunsa, miksi yksikön they on vuosisatoja vanhempi kuin sääntö, jonka mukaan englannin ”he” kattaa kaikki, miten kiinan merkki, joka vastaa englannin sanaa ”she”, syntyi noin sata vuotta sitten, mitä tekoälyavustaja tekee, kun tšekin kielioppi pakottaa sen valitsemaan suvun, ja miten ruotsi sai uuden pronominin ilman, että kukaan äänesti siitä.

Lähteet: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, piirre 44A; Oxford English Dictionary ja Merriam-Webster yksikön they -pronominista; A. Fisher, A New Grammar (1745); Interpretation Act 1850, 4 §; Baijerin osavaltion hallitus, päätös 19. maaliskuuta 2024; Le Robert -verkkosanakirja, hakusana ”iel” (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Unkarin kansalliskokous, äänestys 19. toukokuuta 2020; Svenska Akademiens ordlista (2015).

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/why-does-your-language-want-to-know-your-gender/

LUVUT
00:00 ”I was tired yesterday”
01:11 Mitkä kielet ovat poikkeuksia?
01:43 Kolme paikkaa, joihin suku piiloutuu
02:43 Englanti: yksi pieni nurkka
03:38 Miten englanti menetti sukunsa
04:12 Sääntöä vanhempi
04:37 Saksa: substantiivit
05:25 Ranska ja kiina: vain kirjoituksessa
06:49 Tšekki: suku joka lauseessa
08:23 Tekoäly, jonka on pakko valita
08:59 Puola ja heprea
10:03 Kielet, jotka eivät kysy koskaan
11:14 Kieli ja yhteiskunta
11:40 Miten ruotsi sai sanan ”hen”
12:09 Miksi se siis haluaa tietää?

KUVALÄHTEET
Unkarin parlamenttitalo, Budapest — Laurens R. Krol, CC BY 4.0
Wikimedia Commonsin kautta
Beowulf-käsikirjoituksen sivu (British Library, Cotton MS Vitellius A XV) on tekijänoikeusvapaa (public domain).

ÄÄNILÄHTEET
Tšekinkieliset fraasit: Piper-ääni ”kasandra”, aineiston tekijä Ondřej Šimek, CC BY 4.0
Ranskankieliset fraasit: Piper-ääni ”siwis”, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Lisenssi: creativecommons.org/licenses/by/4.0
```

---

## Français (`fr`)

```
Pourquoi ta langue veut-elle connaître ton genre ?
```

```
En anglais, « I was tired yesterday » ne dit rien de toi. En tchèque, impossible de dire cette phrase sans faire un choix : un homme dit une chose, une femme en dit une autre. Alors pourquoi certaines langues veulent-elles connaître ton genre, alors que d'autres ne posent jamais la question ?

Cette vidéo explore où les langues mettent vraiment le genre : dans un seul pronom (l'anglais), dans les noms (l'allemand), seulement à l'écrit (le français et le chinois), dans presque chaque phrase (le tchèque et le polonais), dans le mot « tu » (l'hébreu), ou nulle part (le finnois, le hongrois, le turc). En chemin : comment l'anglais a perdu ses genres grammaticaux, pourquoi le they singulier a des siècles de plus que la règle selon laquelle « he » englobe tout le monde, comment le caractère chinois pour « elle » a été créé il y a une centaine d'années, ce que fait un assistant IA quand la grammaire tchèque l'oblige à choisir un genre, et comment le suédois a obtenu un nouveau pronom sans que personne ne vote.

Sources : A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, trait 44A ; Oxford English Dictionary et Merriam-Webster sur le they singulier ; A. Fisher, A New Grammar (1745) ; Interpretation Act 1850, section 4 ; gouvernement de l'État de Bavière, décision du 19 mars 2024 ; dictionnaire en ligne Le Robert, entrée « iel » (2021) ; C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog ; J. Dukaj, Perfekcyjna niedoskonałość (2004) ; A. Caliskan et al., Science (2017) ; Google, Reducing gender bias in Google Translate (2018) ; Assemblée nationale hongroise, vote du 19 mai 2020 ; Svenska Akademiens ordlista (2015).

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/why-does-your-language-want-to-know-your-gender/

CHAPITRES
00:00 « I was tired yesterday »
01:11 Quelles langues sont inhabituelles ?
01:43 Trois endroits où le genre se cache
02:43 L'anglais : un petit recoin
03:38 Comment l'anglais a perdu ses genres
04:12 Plus ancien que la règle
04:37 L'allemand : les noms
05:25 Français et chinois : seulement à l'écrit
06:49 Le tchèque : le genre dans chaque phrase
08:23 L'IA qui doit choisir
08:59 Le polonais et l'hébreu
10:03 Les langues qui ne demandent jamais
11:14 Langue et société
11:40 Comment le suédois a eu « hen »
12:09 Alors, pourquoi veut-elle savoir ?

CRÉDITS DES IMAGES
Bâtiment du Parlement hongrois, Budapest — Laurens R. Krol, CC BY 4.0
via Wikimedia Commons
La page du manuscrit de Beowulf (British Library, Cotton MS Vitellius A XV) est dans le domaine public.

CRÉDITS DES VOIX
Phrases en tchèque : voix Piper « kasandra », jeu de données d'Ondřej Šimek, CC BY 4.0
Phrases en français : voix Piper « siwis », SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licence : creativecommons.org/licenses/by/4.0
```

---

## Bahasa Indonesia (`id`)

```
Kenapa bahasamu ingin tahu gendermu?
```

```
Dalam bahasa Inggris, "I was tired yesterday" sama sekali tidak menyebut apa pun tentang dirimu. Dalam bahasa Ceko, kamu tidak bisa mengatakannya tanpa harus memilih: laki-laki mengatakan satu hal, perempuan mengatakan hal lain. Jadi, kenapa sebagian bahasa ingin tahu gendermu, sementara yang lain tidak pernah bertanya?

Video ini menelusuri di mana sebenarnya bahasa-bahasa menaruh gender: di satu kata ganti saja (bahasa Inggris), di kata benda (bahasa Jerman), hanya dalam tulisan (bahasa Prancis dan Tionghoa), di hampir setiap kalimat (bahasa Ceko dan Polandia), di kata "kamu" (bahasa Ibrani), atau tidak di mana pun (bahasa Finlandia, Hungaria, dan Turki). Video ini juga membahas bagaimana bahasa Inggris kehilangan gender gramatikalnya, kenapa "they" tunggal berabad-abad lebih tua daripada aturan bahwa "he" mencakup semua orang, bagaimana aksara Tionghoa untuk "she" diciptakan sekitar seratus tahun lalu, apa yang dilakukan asisten AI ketika tata bahasa Ceko memaksanya memilih gender, dan bagaimana bahasa Swedia mendapat kata ganti baru tanpa pemungutan suara sama sekali.

Sumber: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, fitur 44A; Oxford English Dictionary dan Merriam-Webster tentang "they" tunggal; A. Fisher, A New Grammar (1745); Interpretation Act 1850, pasal 4; pemerintah negara bagian Bavaria, keputusan 19 Maret 2024; kamus daring Le Robert, entri "iel" (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Majelis Nasional Hungaria, pemungutan suara 19 Mei 2020; Svenska Akademiens ordlista (2015).

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/why-does-your-language-want-to-know-your-gender/

BAB
00:00 "I was tired yesterday"
01:11 Bahasa mana yang tidak biasa?
01:43 Tiga tempat gender bersembunyi
02:43 Bahasa Inggris: satu sudut kecil
03:38 Bagaimana bahasa Inggris kehilangan gendernya
04:12 Lebih tua daripada aturannya
04:37 Bahasa Jerman: kata benda
05:25 Bahasa Prancis dan Tionghoa: hanya dalam tulisan
06:49 Bahasa Ceko: gender di setiap kalimat
08:23 AI yang harus memilih
08:59 Bahasa Polandia dan Ibrani
10:03 Bahasa yang tidak pernah bertanya
11:14 Bahasa dan masyarakat
11:40 Bagaimana bahasa Swedia mendapat "hen"
12:09 Jadi, kenapa ia ingin tahu?

KREDIT GAMBAR
Gedung Parlemen Hungaria, Budapest — Laurens R. Krol, CC BY 4.0
melalui Wikimedia Commons
Halaman naskah Beowulf (British Library, Cotton MS Vitellius A XV) berada dalam domain publik.

KREDIT SUARA
Frasa bahasa Ceko: suara Piper "kasandra", dataset oleh Ondřej Šimek, CC BY 4.0
Frasa bahasa Prancis: suara Piper "siwis", SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Lisensi: creativecommons.org/licenses/by/4.0
```

---

## Italiano (`it`)

```
Perché la tua lingua vuole conoscere il tuo genere?
```

```
In inglese, «I was tired yesterday» non dice nulla di te. In ceco questa frase non la puoi dire senza fare una scelta: un uomo dice una cosa, una donna un'altra. Allora perché alcune lingue vogliono conoscere il tuo genere, e altre non lo chiedono mai?

Questo video esplora dove le lingue mettono davvero il genere: in un solo pronome (l'inglese), nei sostantivi (il tedesco), solo per iscritto (il francese e il cinese), in quasi ogni frase (il ceco e il polacco), nella parola «tu» (l'ebraico), o da nessuna parte (il finlandese, l'ungherese, il turco). Strada facendo: come l'inglese ha perso i suoi generi grammaticali, perché il they singolare è più vecchio di secoli della regola per cui «he» include tutti, come è nato circa cent'anni fa il carattere cinese per «lei», che cosa fa un assistente IA quando la grammatica ceca lo costringe a scegliere un genere, e come lo svedese ha ottenuto un nuovo pronome senza che nessuno lo votasse.

Fonti: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, tratto 44A; Oxford English Dictionary e Merriam-Webster sul they singolare; A. Fisher, A New Grammar (1745); Interpretation Act 1850, sezione 4; governo del Land di Baviera, delibera del 19 marzo 2024; dizionario online Le Robert, voce «iel» (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Assemblea nazionale ungherese, voto del 19 maggio 2020; Svenska Akademiens ordlista (2015).

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/why-does-your-language-want-to-know-your-gender/

CAPITOLI
00:00 «I was tired yesterday»
01:11 Quali lingue sono insolite?
01:43 Tre posti dove si nasconde il genere
02:43 L'inglese: un piccolo angolo
03:38 Come l'inglese ha perso i suoi generi
04:12 Più vecchio della regola
04:37 Il tedesco: i sostantivi
05:25 Francese e cinese: solo per iscritto
06:49 Il ceco: il genere in ogni frase
08:23 L'IA che deve scegliere
08:59 Polacco ed ebraico
10:03 Le lingue che non chiedono mai
11:14 Lingua e società
11:40 Come lo svedese ha avuto «hen»
12:09 Allora perché vuole saperlo?

CREDITI DELLE IMMAGINI
Palazzo del Parlamento ungherese, Budapest — Laurens R. Krol, CC BY 4.0
tramite Wikimedia Commons
La pagina del manoscritto del Beowulf (British Library, Cotton MS Vitellius A XV) è di pubblico dominio.

CREDITI DELLE VOCI
Frasi in ceco: voce Piper «kasandra», dataset di Ondřej Šimek, CC BY 4.0
Frasi in francese: voce Piper «siwis», SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licenza: creativecommons.org/licenses/by/4.0
```

---

## Deutsch (`de`)

```
Warum will deine Sprache dein Geschlecht wissen?
```

```
Auf Englisch verrät „I was tired yesterday“ nichts über dich. Auf Tschechisch kannst du den Satz nicht sagen, ohne dich zu entscheiden: Ein Mann sagt das eine, eine Frau das andere. Warum wollen manche Sprachen also dein Geschlecht wissen, und andere fragen nie danach?

Dieses Video schaut sich an, wo Sprachen das Geschlecht tatsächlich unterbringen: in einem einzigen Pronomen (Englisch), in den Substantiven (Deutsch), nur in der Schrift (Französisch und Chinesisch), in fast jedem Satz (Tschechisch und Polnisch), im Wort „du“ (Hebräisch) oder nirgends (Finnisch, Ungarisch, Türkisch). Dabei erfährst du, wie das Englische seine grammatischen Geschlechter verlor, warum das Singular-they Jahrhunderte älter ist als die Regel, dass „he“ alle einschließt, wie das chinesische Schriftzeichen für „sie“ vor etwa hundert Jahren entstand, was ein KI-Assistent tut, wenn ihn die tschechische Grammatik zwingt, ein Geschlecht zu wählen, und wie das Schwedische ein neues Pronomen bekam, ohne dass jemand darüber abgestimmt hätte.

Quellen: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, Merkmal 44A; Oxford English Dictionary und Merriam-Webster zum Singular-they; A. Fisher, A New Grammar (1745); Interpretation Act 1850, § 4; Bayerische Staatsregierung, Beschluss vom 19. März 2024; Online-Wörterbuch Le Robert, Eintrag „iel“ (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Ungarische Nationalversammlung, Abstimmung vom 19. Mai 2020; Svenska Akademiens ordlista (2015).

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/why-does-your-language-want-to-know-your-gender/

KAPITEL
00:00 „I was tired yesterday“
01:11 Welche Sprachen sind ungewöhnlich?
01:43 Drei Orte, an denen sich Geschlecht versteckt
02:43 Englisch: eine kleine Ecke
03:38 Wie das Englische seine Genera verlor
04:12 Älter als die Regel
04:37 Deutsch: die Substantive
05:25 Französisch und Chinesisch: nur in der Schrift
06:49 Tschechisch: Geschlecht in jedem Satz
08:23 Die KI, die sich entscheiden muss
08:59 Polnisch und Hebräisch
10:03 Sprachen, die nie fragen
11:14 Sprache und Gesellschaft
11:40 Wie das Schwedische zu „hen“ kam
12:09 Warum will sie es also wissen?

BILDNACHWEISE
Ungarisches Parlamentsgebäude, Budapest — Laurens R. Krol, CC BY 4.0
über Wikimedia Commons
Die Seite der Beowulf-Handschrift (British Library, Cotton MS Vitellius A XV) ist gemeinfrei.

STIMMEN
Tschechische Sätze: Piper-Stimme „kasandra“, Datensatz von Ondřej Šimek, CC BY 4.0
Französische Sätze: Piper-Stimme „siwis“, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Lizenz: creativecommons.org/licenses/by/4.0
```

---

## Polski (`pl`)

```
Dlaczego twój język chce znać twoją płeć?
```

```
Po angielsku „I was tired yesterday” nic o tobie nie mówi. Po czesku nie da się powiedzieć tego zdania bez dokonania wyboru: mężczyzna mówi jedno, kobieta drugie. Dlaczego więc niektóre języki chcą znać twoją płeć, a inne nigdy o nią nie pytają?

Ten film sprawdza, gdzie języki naprawdę umieszczają rodzaj: w jednym zaimku (angielski), w rzeczownikach (niemiecki), tylko w piśmie (francuski i chiński), niemal w każdym zdaniu (czeski i polski), w słowie „ty” (hebrajski) albo nigdzie (fiński, węgierski, turecki). Po drodze: jak angielski stracił rodzaje gramatyczne, dlaczego „they” w liczbie pojedynczej jest o wieki starsze niż zasada, że „he” obejmuje wszystkich, jak mniej więcej sto lat temu powstał chiński znak oznaczający „ona”, co robi asystent AI, kiedy czeska gramatyka zmusza go do wyboru rodzaju, i jak szwedzki dostał nowy zaimek, choć nikt nad nim nie głosował.

Źródła: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, cecha 44A; Oxford English Dictionary i Merriam-Webster o „they” w liczbie pojedynczej; A. Fisher, A New Grammar (1745); Interpretation Act 1850, § 4; rząd Bawarii, uchwała z 19 marca 2024 r.; słownik internetowy Le Robert, hasło „iel” (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Zgromadzenie Narodowe Węgier, głosowanie z 19 maja 2020 r.; Svenska Akademiens ordlista (2015).

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/why-does-your-language-want-to-know-your-gender/

ROZDZIAŁY
00:00 „I was tired yesterday”
01:11 Które języki są nietypowe?
01:43 Trzy miejsca, w których chowa się rodzaj
02:43 Angielski: jeden mały zakątek
03:38 Jak angielski stracił rodzaje
04:12 Starsze niż zasada
04:37 Niemiecki: rzeczowniki
05:25 Francuski i chiński: tylko w piśmie
06:49 Czeski: rodzaj w każdym zdaniu
08:23 Asystent AI, który musi wybrać
08:59 Polski i hebrajski
10:03 Języki, które nigdy nie pytają
11:14 Język i społeczeństwo
11:40 Jak szwedzki dostał „hen”
12:09 Dlaczego więc chce to wiedzieć?

ŹRÓDŁA ZDJĘĆ
Gmach Parlamentu Węgier, Budapeszt — Laurens R. Krol, CC BY 4.0
z Wikimedia Commons
Strona rękopisu „Beowulfa” (British Library, Cotton MS Vitellius A XV) jest w domenie publicznej.

ŹRÓDŁA GŁOSÓW
Frazy po czesku: głos Piper „kasandra”, zbiór danych: Ondřej Šimek, CC BY 4.0
Frazy po francusku: głos Piper „siwis”, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licencja: creativecommons.org/licenses/by/4.0
```

---

## Português (Brasil) (`pt-BR`)

```
Por que a sua língua quer saber o seu gênero?
```

```
Em inglês, “I was tired yesterday” não diz nada sobre você. Em tcheco, não dá para dizer essa frase sem fazer uma escolha: um homem diz uma coisa, uma mulher diz outra. Então, por que algumas línguas querem saber o seu gênero, e outras nunca perguntam?

Este vídeo mostra onde as línguas realmente colocam o gênero: num único pronome (inglês), nos substantivos (alemão), só na escrita (francês e chinês), em quase toda frase (tcheco e polonês), na palavra “você” (hebraico) ou em lugar nenhum (finlandês, húngaro, turco). No caminho: como o inglês perdeu os seus gêneros gramaticais, por que o they singular é séculos mais antigo do que a regra de que “he” inclui todo mundo, como o caractere chinês para “ela” foi criado há cerca de cem anos, o que um assistente de IA faz quando a gramática tcheca o obriga a escolher um gênero, e como o sueco ganhou um pronome novo sem que houvesse nenhuma votação.

Fontes: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, traço 44A; Oxford English Dictionary e Merriam-Webster sobre o they singular; A. Fisher, A New Grammar (1745); Interpretation Act 1850, seção 4; governo estadual da Baviera, decisão de 19 de março de 2024; dicionário on-line Le Robert, verbete “iel” (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Assembleia Nacional da Hungria, votação de 19 de maio de 2020; Svenska Akademiens ordlista (2015).

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/why-does-your-language-want-to-know-your-gender/

CAPÍTULOS
00:00 “I was tired yesterday”
01:11 Quais línguas são incomuns?
01:43 Três lugares onde o gênero se esconde
02:43 Inglês: um cantinho
03:38 Como o inglês perdeu os seus gêneros
04:12 Mais antigo que a regra
04:37 Alemão: os substantivos
05:25 Francês e chinês: só na escrita
06:49 Tcheco: gênero em toda frase
08:23 A IA que precisa escolher
08:59 Polonês e hebraico
10:03 Línguas que nunca perguntam
11:14 Língua e sociedade
11:40 Como o sueco ganhou o “hen”
12:09 Então, por que ela quer saber?

CRÉDITOS DAS IMAGENS
Edifício do Parlamento húngaro, Budapeste — Laurens R. Krol, CC BY 4.0
via Wikimedia Commons
A página do manuscrito de Beowulf (British Library, Cotton MS Vitellius A XV) está em domínio público.

CRÉDITOS DAS VOZES
Frases em tcheco: voz do Piper “kasandra”, conjunto de dados de Ondřej Šimek, CC BY 4.0
Frases em francês: voz do Piper “siwis”, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licença: creativecommons.org/licenses/by/4.0
```

---

## Türkçe (`tr`)

```
Dilin neden senin cinsiyetini bilmek istiyor?
```

```
İngilizcede “I was tired yesterday” senin hakkında hiçbir şey söylemez. Çekçede bu cümleyi bir seçim yapmadan söyleyemezsin: erkek bir şey söyler, kadın başka bir şey. Peki neden bazı diller senin cinsiyetini bilmek istiyor da bazıları hiç sormuyor?

Bu video, dillerin cinsiyeti aslında nereye koyduğuna bakıyor: tek bir zamire (İngilizce), isimlere (Almanca), yalnızca yazıya (Fransızca ve Çince), neredeyse her cümleye (Çekçe ve Lehçe), “sen” kelimesine (İbranice) ya da hiçbir yere (Fince, Macarca, Türkçe). Videoda şu konulara da değiniliyor: İngilizcenin dilbilgisel cinsiyetlerini nasıl kaybettiği, tekil “they”in neden “he”nin herkesi kapsadığı kuralından yüzyıllarca daha eski olduğu, Çincede “she” için kullanılan karakterin yaklaşık yüz yıl önce nasıl yaratıldığı, Çek dilbilgisi bir yapay zekâ asistanını cinsiyet seçmeye zorladığında onun ne yaptığı ve İsveççenin kimse oylamadan nasıl yeni bir zamir edindiği.

Kaynaklar: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, özellik 44A; Oxford English Dictionary ve Merriam-Webster, tekil “they” üzerine; A. Fisher, A New Grammar (1745); Interpretation Act 1850, madde 4; Bavyera eyalet hükümeti, 19 Mart 2024 tarihli karar; Le Robert çevrimiçi sözlüğü, “iel” maddesi (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Macaristan Ulusal Meclisi, 19 Mayıs 2020 tarihli oylama; Svenska Akademiens ordlista (2015).

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/why-does-your-language-want-to-know-your-gender/

BÖLÜMLER
00:00 “I was tired yesterday”
01:11 Hangi diller sıra dışı?
01:43 Cinsiyetin saklanabileceği üç yer
02:43 İngilizce: küçük bir köşe
03:38 İngilizce cinsiyetlerini nasıl kaybetti?
04:12 Kuraldan daha eski
04:37 Almanca: isimler
05:25 Fransızca ve Çince: yalnızca yazıda
06:49 Çekçe: her cümlede cinsiyet
08:23 Seçmek zorunda kalan yapay zekâ
08:59 Lehçe ve İbranice
10:03 Hiç sormayan diller
11:14 Dil ve toplum
11:40 İsveççe “hen”i nasıl edindi?
12:09 Peki neden bilmek istiyor?

GÖRSEL KAYNAKLARI
Macaristan Parlamento Binası, Budapeşte — Laurens R. Krol, CC BY 4.0
Wikimedia Commons aracılığıyla
Beowulf el yazmasının bu sayfası (British Library, Cotton MS Vitellius A XV) kamu malıdır.

SES KAYNAKLARI
Çekçe ifadeler: Piper sesi “kasandra”, veri seti: Ondřej Šimek, CC BY 4.0
Fransızca ifadeler: Piper sesi “siwis”, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Lisans: creativecommons.org/licenses/by/4.0
```

---

## Українська (`uk`)

```
Чому твоя мова хоче знати твою стать?
```

```
Англійською «I was tired yesterday» нічого про тебе не каже. Чеською це речення не скажеш, не зробивши вибору: чоловік каже одне, жінка — інше. То чому одні мови хочуть знати твою стать, а інші ніколи не питають?

У цьому відео ми дивимося, де мови насправді позначають рід: в одному-єдиному займеннику (англійська), в іменниках (німецька), лише на письмі (французька й китайська), майже в кожному реченні (чеська й польська), у слові «ти» (іврит) або ніде (фінська, угорська, турецька). А ще: як англійська втратила граматичні роди, чому «they» в однині на кілька століть старше за правило, що «he» охоплює всіх, як близько ста років тому з'явився китайський ієрогліф для «вона», що робить ШІ-асистент, коли чеська граматика змушує його вибрати рід, і як шведська отримала новий займенник без жодного голосування.

Джерела: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, ознака 44A; Oxford English Dictionary і Merriam-Webster про «they» в однині; A. Fisher, A New Grammar (1745); Interpretation Act 1850, розд. 4; уряд Баварії, рішення від 19 березня 2024 року; онлайн-словник Le Robert, стаття «iel» (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Національні збори Угорщини, голосування 19 травня 2020 року; Svenska Akademiens ordlista (2015).

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/why-does-your-language-want-to-know-your-gender/

РОЗДІЛИ
00:00 «I was tired yesterday»
01:11 Які мови незвичні?
01:43 Три місця, де ховається рід
02:43 Англійська: один маленький куточок
03:38 Як англійська втратила роди
04:12 Старше за правило
04:37 Німецька: іменники
05:25 Французька й китайська: лише на письмі
06:49 Чеська: рід у кожному реченні
08:23 ШІ, якому доводиться вибирати
08:59 Польська та іврит
10:03 Мови, які ніколи не питають
11:14 Мова і суспільство
11:40 Як шведська отримала «hen»
12:09 То чому вона хоче знати?

АВТОРИ ЗОБРАЖЕНЬ
Будівля парламенту Угорщини, Будапешт — Laurens R. Krol, CC BY 4.0
з Wikimedia Commons
Сторінка рукопису «Беовульфа» (British Library, Cotton MS Vitellius A XV) перебуває в суспільному надбанні.

АВТОРИ ГОЛОСІВ
Чеські фрази: голос Piper «kasandra», набір даних: Ondřej Šimek, CC BY 4.0
Французькі фрази: голос Piper «siwis», SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Ліцензія: creativecommons.org/licenses/by/4.0
```

---

## Tiếng Việt (`vi`)

```
Tại sao ngôn ngữ của bạn lại muốn biết giới tính của bạn?
```

```
Trong tiếng Anh, câu "I was tired yesterday" chẳng nói gì về bạn. Trong tiếng Séc, bạn không thể nói câu đó mà không phải lựa chọn: đàn ông nói một kiểu, phụ nữ nói một kiểu khác. Vậy tại sao có những ngôn ngữ muốn biết giới tính của bạn, còn những ngôn ngữ khác thì không bao giờ hỏi?

Video này tìm hiểu xem các ngôn ngữ thực sự thể hiện giống ngữ pháp ở đâu: trong một đại từ duy nhất (tiếng Anh), trong danh từ (tiếng Đức), chỉ trong chữ viết (tiếng Pháp và tiếng Trung), trong gần như mọi câu (tiếng Séc và tiếng Ba Lan), trong từ "bạn" (tiếng Hebrew), hoặc chẳng ở đâu cả (tiếng Phần Lan, tiếng Hungary, tiếng Thổ Nhĩ Kỳ). Video cũng giải thích tiếng Anh đã mất các giống ngữ pháp như thế nào, vì sao "they" số ít lâu đời hơn hàng thế kỷ so với quy tắc rằng "he" bao gồm tất cả mọi người, chữ Hán dành cho "she" ra đời cách đây khoảng một trăm năm như thế nào, một trợ lý AI làm gì khi ngữ pháp tiếng Séc buộc nó phải chọn giống ngữ pháp, và làm thế nào tiếng Thụy Điển có thêm một đại từ mới mà không hề có cuộc bỏ phiếu nào.

Nguồn: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, đặc điểm 44A; Oxford English Dictionary và Merriam-Webster về "they" số ít; A. Fisher, A New Grammar (1745); Interpretation Act 1850, mục 4; chính quyền bang Bayern, quyết định ngày 19 tháng 3 năm 2024; từ điển trực tuyến Le Robert, mục từ "iel" (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Quốc hội Hungary, cuộc bỏ phiếu ngày 19 tháng 5 năm 2020; Svenska Akademiens ordlista (2015).

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/why-does-your-language-want-to-know-your-gender/

CHƯƠNG
00:00 "I was tired yesterday"
01:11 Ngôn ngữ nào mới là khác thường?
01:43 Ba nơi giống ngữ pháp ẩn mình
02:43 Tiếng Anh: một góc nhỏ
03:38 Tiếng Anh đã mất các giống như thế nào
04:12 Lâu đời hơn cả quy tắc
04:37 Tiếng Đức: danh từ
05:25 Tiếng Pháp và tiếng Trung: chỉ trong chữ viết
06:49 Tiếng Séc: giống ngữ pháp trong mọi câu
08:23 AI buộc phải chọn
08:59 Tiếng Ba Lan và tiếng Hebrew
10:03 Những ngôn ngữ không bao giờ hỏi
11:14 Ngôn ngữ và xã hội
11:40 Tiếng Thụy Điển có "hen" như thế nào
12:09 Vậy tại sao nó muốn biết?

NGUỒN HÌNH ẢNH
Tòa nhà Quốc hội Hungary, Budapest — Laurens R. Krol, CC BY 4.0
qua Wikimedia Commons
Trang bản thảo Beowulf (British Library, Cotton MS Vitellius A XV) thuộc phạm vi công cộng.

NGUỒN GIỌNG ĐỌC
Các câu tiếng Séc: giọng Piper "kasandra", bộ dữ liệu của Ondřej Šimek, CC BY 4.0
Các câu tiếng Pháp: giọng Piper "siwis", SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Giấy phép: creativecommons.org/licenses/by/4.0
```

---

## Čeština (`cs`)

```
Proč chce tvůj jazyk znát tvoje pohlaví?
```

```
Anglická věta „I was tired yesterday“ o tobě nic neprozradí. Česky ji bez volby neřekneš: muž řekne jedno, žena druhé. Proč tedy některé jazyky chtějí znát tvoje pohlaví a jiné se nikdy neptají?

Video zkoumá, kam jazyky rod doopravdy dávají: do jediného zájmena (angličtina), do podstatných jmen (němčina), jen do písma (francouzština a čínština), skoro do každé věty (čeština a polština), do slova „ty“ (hebrejština), nebo nikam (finština, maďarština, turečtina). A cestou: jak angličtina přišla o gramatické rody, proč je singulární „they“ o staletí starší než pravidlo, že „he“ zahrnuje všechny, jak asi před sto lety vznikl čínský znak pro „ona“, co udělá AI asistent, když ho česká gramatika donutí vybrat si rod, a jak švédština dostala nové zájmeno, aniž by se o něm hlasovalo.

Zdroje: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, rys 44A; Oxford English Dictionary a Merriam-Webster o singulárním „they“; A. Fisher, A New Grammar (1745); Interpretation Act 1850, § 4; bavorská zemská vláda, usnesení z 19. března 2024; online slovník Le Robert, heslo „iel“ (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); maďarské Národní shromáždění, hlasování z 19. května 2020; Svenska Akademiens ordlista (2015).

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/why-does-your-language-want-to-know-your-gender/

KAPITOLY
00:00 „I was tired yesterday“
01:11 Které jazyky jsou neobvyklé?
01:43 Tři místa, kde se rod schovává
02:43 Angličtina: jeden malý kout
03:38 Jak angličtina přišla o rody
04:12 Starší než pravidlo
04:37 Němčina: podstatná jména
05:25 Francouzština a čínština: jen v písmu
06:49 Čeština: rod v každé větě
08:23 AI, která si musí vybrat
08:59 Polština a hebrejština
10:03 Jazyky, které se neptají
11:14 Jazyk a společnost
11:40 Jak švédština přišla k „hen“
12:09 Proč to tedy chce vědět?

ZDROJE OBRÁZKŮ
Budova maďarského parlamentu, Budapešť — Laurens R. Krol, CC BY 4.0
z Wikimedia Commons
Stránka rukopisu Beowulfa (British Library, Cotton MS Vitellius A XV) je volné dílo.

ZDROJE HLASŮ
České fráze: hlas Piper „kasandra“, autor datasetu Ondřej Šimek, CC BY 4.0
Francouzské fráze: hlas Piper „siwis“, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licence: creativecommons.org/licenses/by/4.0
```

---

## Español (`es`)

```
¿Por qué tu idioma quiere saber tu género?
```

```
En inglés, «I was tired yesterday» no dice nada sobre ti. En checo no puedes decir esa frase sin tomar una decisión: un hombre dice una cosa y una mujer, otra. Entonces, ¿por qué algunas lenguas quieren saber tu género y otras nunca preguntan?

Este vídeo explora dónde ponen realmente el género las lenguas: en un solo pronombre (el inglés), en los sustantivos (el alemán), solo por escrito (el francés y el chino), en casi cada frase (el checo y el polaco), en la palabra «tú» (el hebreo) o en ningún sitio (el finés, el húngaro, el turco). Por el camino: cómo perdió el inglés sus géneros gramaticales, por qué el they singular es siglos más antiguo que la regla de que «he» incluye a todo el mundo, cómo se creó hace unos cien años el carácter chino para «ella», qué hace un asistente de IA cuando la gramática checa lo obliga a elegir un género, y cómo el sueco consiguió un pronombre nuevo sin que nadie lo votara.

Fuentes: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, rasgo 44A; Oxford English Dictionary y Merriam-Webster sobre el they singular; A. Fisher, A New Grammar (1745); Interpretation Act 1850, sección 4; Gobierno de Baviera, decisión del 19 de marzo de 2024; diccionario en línea Le Robert, entrada «iel» (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Asamblea Nacional de Hungría, votación del 19 de mayo de 2020; Svenska Akademiens ordlista (2015).

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/why-does-your-language-want-to-know-your-gender/

CAPÍTULOS
00:00 «I was tired yesterday»
01:11 ¿Qué lenguas son las raras?
01:43 Tres sitios donde se esconde el género
02:43 El inglés: un pequeño rincón
03:38 Cómo perdió el inglés sus géneros
04:12 Más antiguo que la regla
04:37 El alemán: los sustantivos
05:25 Francés y chino: solo por escrito
06:49 El checo: género en cada frase
08:23 La IA que tiene que elegir
08:59 Polaco y hebreo
10:03 Lenguas que nunca preguntan
11:14 Lengua y sociedad
11:40 Cómo consiguió el sueco «hen»
12:09 Entonces, ¿por qué quiere saberlo?

CRÉDITOS DE LAS IMÁGENES
Edificio del Parlamento húngaro, Budapest — Laurens R. Krol, CC BY 4.0
vía Wikimedia Commons
La página del manuscrito de Beowulf (British Library, Cotton MS Vitellius A XV) es de dominio público.

CRÉDITOS DE LAS VOCES
Frases en checo: voz de Piper «kasandra», conjunto de datos de Ondřej Šimek, CC BY 4.0
Frases en francés: voz de Piper «siwis», SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licencia: creativecommons.org/licenses/by/4.0
```

---

## Svenska (`sv`)

```
Varför vill ditt språk veta ditt kön?
```

```
På engelska säger ”I was tired yesterday” ingenting om dig. På tjeckiska kan du inte säga meningen utan att göra ett val: en man säger en sak, en kvinna en annan. Så varför vill vissa språk veta ditt kön, medan andra aldrig frågar?

Den här videon tittar på var språk faktiskt markerar genus: i ett enda pronomen (engelska), i substantiven (tyska), bara i skrift (franska och kinesiska), i nästan varje mening (tjeckiska och polska), i ordet ”du” (hebreiska) eller ingenstans alls (finska, ungerska, turkiska). På vägen: hur engelskan förlorade sina grammatiska genus, varför singular they är århundraden äldre än regeln att ”he” omfattar alla, hur det kinesiska tecknet för ”hon” skapades för ungefär hundra år sedan, vad en AI-assistent gör när tjeckisk grammatik tvingar den att välja genus, och hur svenskan fick ett nytt pronomen utan att någon röstade om det.

Källor: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, drag 44A; Oxford English Dictionary och Merriam-Webster om singular they; A. Fisher, A New Grammar (1745); Interpretation Act 1850, § 4; Bayerns delstatsregering, beslut den 19 mars 2024; nätordboken Le Robert, uppslagsordet ”iel” (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Ungerns nationalförsamling, omröstning den 19 maj 2020; Svenska Akademiens ordlista (2015).

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/why-does-your-language-want-to-know-your-gender/

KAPITEL
00:00 ”I was tired yesterday”
01:11 Vilka språk är ovanliga?
01:43 Tre ställen där genus gömmer sig
02:43 Engelskan: ett litet hörn
03:38 Hur engelskan förlorade sina genus
04:12 Äldre än regeln
04:37 Tyskan: substantiven
05:25 Franska och kinesiska: bara i skrift
06:49 Tjeckiskan: genus i varje mening
08:23 AI:n som måste välja
08:59 Polska och hebreiska
10:03 Språk som aldrig frågar
11:14 Språk och samhälle
11:40 Hur svenskan fick ”hen”
12:09 Så varför vill det veta?

BILDKÄLLOR
Ungerska parlamentsbyggnaden, Budapest — Laurens R. Krol, CC BY 4.0
via Wikimedia Commons
Sidan ur Beowulfhandskriften (British Library, Cotton MS Vitellius A XV) är fri från upphovsrätt (public domain).

RÖSTKÄLLOR
Tjeckiska fraser: Piper-rösten ”kasandra”, dataset av Ondřej Šimek, CC BY 4.0
Franska fraser: Piper-rösten ”siwis”, SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licens: creativecommons.org/licenses/by/4.0
```
