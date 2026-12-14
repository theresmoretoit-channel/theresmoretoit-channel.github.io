# Lokalizace — 203 „What Would It Take to Ban Alcohol?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.
Překlady scénáře prošly Codexem `high` a nálezy jsou zapracované (commit 89291742f), takže nahrávat
se smí.

**Co se NEPŘEKLÁDÁ:**

- vlastní jména (Gorbačov v pravopisu daného `script.<kód>.md`, Bihar, Vinayaraj, Wikimedia Commons);
- ve zdrojích **autoři, instituce, názvy časopisů, zpráv a zákonů** (American Economic Journal,
  Addiction, The Lancet, BMJ, IARC Monographs, Tobacco and Vapes Act 2026, Monitoring the Future,
  HMRC, ONS, NHS Digital, WHO Regional Office for Europe…); přeložené je jen úvodní „Sources:“
  a spojka „and“ mezi autory (Bhattacharya, Gathmann a Miller; Miron a Zwiebel; Doll a Hill;
  Martinez-Matyszczyk, Cook a Kerr), „et al.“ zůstává. Ve švédštině je Statistics Sweden pod
  vlastním jménem (*Statistiska centralbyrån*);
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- v IMAGE CREDITS **název snímku, autor a licence** (`… — Vinayaraj, CC BY-SA 4.0`); přeložený je
  nadpis, „via Wikimedia Commons“, „Licence:“ (jediná licence, proto jednotné číslo) a věta
  o public domain;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** zatím chybí — doplní ho `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Terminologie podle `script.<kód>.md`:** titul = otázka ze S66 daného jazyka bez úvodní spojky,
poslední věta prvního odstavce = S09. Americká prohibice jako v daném jazyce zavedená (pt-BR/es
*Lei Seca / Ley Seca*, uk *сухий закон*, sv *förbudstiden*, fr/de/pl/cs/it/id *Prohibition* v místní
podobě). Islandské pivo jako v S27: „silné pivo“ všude kromě de, kde S27 záměrně říká *normales
Bier* (zakázané bylo běžné pivo), proto v popisu jen *Bierverbot*. Tři zdi ze S32 jako ve scénáři
(it/pl/sv *ostacoli / przeszkody / hinder*, jinde zdi).

**Věcné výhrady z `youtube.md` drží všech třináct jazyků:** milion úmrtí jen „podle pozdějších
odhadů“; zákon v UK zakazuje **prodej**, takže věta o tabáku je všude napsaná jako S37 („žádný obchod
nebude smět prodat“), ne jako zákaz koupě. Kouření „z téměř poloviny“ se týká **britských
dospělých** (1974 je údaj za Velkou Británii), zákon platí pro celé Spojené království.

Registr jako ve scénářích; popis nikoho neoslovuje, takže se nikde neprojeví.

**Codex `high` nad lokalizacemi (2026-12-13, výstup `work/codex/lokalizace.txt`, mimo git):** věcně OK
ve všech třinácti. Přijato: cs první odstavec (*nenastalo víc než milion úmrtí* šlo číst jako „nejvýš
milion“) a *pod desetinu*; it 04:13 *fumatori*; pt-BR/es/uk podíl kuřáků místo „kuřáci klesli“;
sv *färre än var tionde*. U id a vi 04:30 přijata neobratnost, ale ne návrh („nesmí začít kouřit“ —
zákon zakazuje prodej, ne kouření), proto *nesmí koupit* jako anglická kapitola.

---

## Suomi (`fi`)

```
Mitä tarvittaisiin alkoholin kieltämiseen?
```

```
Vuonna 1985 Neuvostoliitto päätti, että sen kansalaiset joivat aivan liikaa, ja teki asialle jotain. Seuraavina vuosina yli miljoona kuolemaa jäi myöhempien arvioiden mukaan yksinkertaisesti tapahtumatta. Kolme vuotta myöhemmin kampanja lopetettiin. Maat ovat yrittäneet saada ihmiset lopettamaan juomisen yhä uudelleen, ja lähes joka kerta ne ovat luovuttaneet. Mitä siis oikeasti tarvittaisiin, jotta alkoholi kiellettäisiin? Ja voisiko niin koskaan todella käydä?

Video seuraa kieltoja, jotka tulivat ja menivät: Gorbatšovin kampanja, Venäjän keisarikunnan vodkakielto vuonna 1914, Yhdysvaltain kieltolaki, Islannin vahvan oluen kielto, joka kesti vuoteen 1989, Ruotsin kansanäänestys vuonna 1922 ja Intian Biharin osavaltio. Sitten vuorossa on tupakka: brittiaikuisista tupakoi aikoinaan lähes puolet, nyt alle joka kymmenes, ja uuden brittilain mukaan mikään kauppa ei saa koskaan myydä savukkeita kenellekään, joka on syntynyt 2009 tai myöhemmin. Lopuksi video panee alkoholin saman testin läpi ja katsoo, mikä saattaa jo olla muuttumassa ilman mitään kieltoa.

Lähteet: J. Bhattacharya, C. Gathmann ja G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron ja J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll ja A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook ja Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/what-would-it-take-to-ban-alcohol/

LUVUT
00:00 Politiikka, joka pelasti henkiä
00:39 Miksi maat luovuttavat yhä uudelleen?
01:02 Gorbatšovin kampanja
01:33 Pontikkaa, sokeria ja ikkunanpesuainetta
02:12 1914: Venäjä kieltää vodkan
02:28 Yhdysvaltain kieltolaki
03:05 Islanti, Espanja ja kala
03:25 Ruotsin kansanäänestys 1922
03:37 Bihar
03:52 Samat kolme seinää
04:13 Miten tupakointi väheni
04:30 Sukupolvi, jolle ei myydä savukkeita
05:08 Todisteet eivät riittäneet
05:26 Savu, joka vahingoittaa muita
06:05 Alkoholi saman testin läpi
07:42 Onko kielto toivoton?
08:11 Jotain saattaa jo olla alkamassa
08:52 Venäjä: vähemmän juomista, ei kieltoa
09:13 Mitä siis tarvittaisiin?

KUVALÄHTEET
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
Wikimedia Commonsin kautta
Lisenssi: creativecommons.org/licenses/by-sa/4.0
Kaikki muut arkistokuvat ovat tekijänoikeusvapaita (public domain).
```

---

## Français (`fr`)

```
Que faudrait-il pour interdire l'alcool ?
```

```
En 1985, l'Union soviétique a décidé que sa population buvait beaucoup trop, et elle a agi. Dans les années qui ont suivi, selon des estimations ultérieures, plus d'un million de décès n'ont tout simplement pas eu lieu. Trois ans plus tard, la campagne a été abandonnée. Les pays ont tenté encore et encore d'empêcher les gens de boire, et presque à chaque fois, ils ont renoncé. Alors, que faudrait-il au juste pour interdire l'alcool ? Et ça pourrait vraiment arriver un jour ?

Cette vidéo suit les interdictions qui sont venues puis reparties : la campagne de Gorbatchev, l'interdiction de la vodka dans l'Empire russe en 1914, la Prohibition américaine, l'interdiction de la bière forte en Islande, qui a duré jusqu'en 1989, le vote suédois de 1922 et l'État indien du Bihar. Elle se tourne ensuite vers le tabac : chez les adultes britanniques, la part de fumeurs est passée de près de la moitié à moins d'un sur dix, et selon une nouvelle loi du Royaume-Uni, aucun magasin n'aura jamais le droit de vendre des cigarettes à quiconque est né en 2009 ou après. Enfin, elle soumet l'alcool au même test et regarde ce qui est peut-être déjà en train de changer, sans la moindre interdiction.

Sources : J. Bhattacharya, C. Gathmann et G. Miller, American Economic Journal: Applied Economics (2013) ; A. Nemtsov, Addiction (2002) ; D. A. Leon et al., The Lancet (1997) ; J. A. Miron et J. Zwiebel, American Economic Review (1991) ; US Commissioner of Internal Revenue, Annual Report (1913) ; Statistics Sweden (SCB) ; R. Doll et A. B. Hill, BMJ (1950) ; T. Hirayama, BMJ (1981) ; IARC Monographs, vol. 44 (1988) ; P. Buykx et al., BMC Public Health (2016) ; A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022) ; Martinez-Matyszczyk, Cook et Kerr, Journal of Studies on Alcohol and Drugs (2026) ; ONS, Adult smoking habits in the UK (2025) ; NHS Digital, Health Survey for England (2022) ; HMRC, Alcohol and Tobacco Bulletins ; Tobacco and Vapes Act 2026 ; Monitoring the Future, University of Michigan ; Gallup (2026) ; WHO Regional Office for Europe (2019) ; G. M. A. Wyper et al., The Lancet (2023).

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/what-would-it-take-to-ban-alcohol/

CHAPITRES
00:00 Une politique qui a sauvé des vies
00:39 Pourquoi les pays finissent-ils par renoncer ?
01:02 La campagne de Gorbatchev
01:33 Alcool maison, sucre et lave-vitre
02:12 1914 : la Russie interdit la vodka
02:28 La Prohibition américaine
03:05 L'Islande, l'Espagne et le poisson
03:25 Le vote suédois de 1922
03:37 Le Bihar
03:52 Les trois mêmes murs
04:13 Comment le tabagisme a reculé
04:30 Une génération à qui on ne vendra jamais de cigarettes
05:08 La preuve ne suffisait pas
05:26 Une fumée qui nuit aux autres
06:05 L'alcool soumis au même test
07:42 Une interdiction est-elle sans espoir ?
08:11 Quelque chose a peut-être déjà commencé
08:52 La Russie : on boit moins, sans interdiction
09:13 Alors, que faudrait-il ?

CRÉDITS DES IMAGES
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
via Wikimedia Commons
Licence : creativecommons.org/licenses/by-sa/4.0
Toutes les autres images d'archives sont dans le domaine public.
```

---

## Bahasa Indonesia (`id`)

```
Apa yang dibutuhkan untuk melarang alkohol?
```

```
Pada 1985, Uni Soviet memutuskan bahwa rakyatnya minum terlalu banyak, lalu bertindak. Dalam beberapa tahun berikutnya, menurut perkiraan belakangan, lebih dari satu juta kematian tidak jadi terjadi. Tiga tahun kemudian, kampanye itu dihentikan. Berbagai negara berulang kali mencoba menghentikan orang minum, dan hampir setiap kali mereka menyerah. Jadi, apa sebenarnya yang dibutuhkan untuk melarang alkohol? Dan mungkinkah itu benar-benar terjadi?

Video ini menelusuri larangan yang datang dan pergi: kampanye Gorbachev, larangan vodka di Kekaisaran Rusia pada 1914, Prohibition di Amerika, larangan bir berkadar alkohol tinggi di Islandia yang bertahan sampai 1989, pemungutan suara di Swedia pada 1922, dan negara bagian Bihar di India. Lalu video beralih ke tembakau: di kalangan orang dewasa Britania, jumlah perokok turun dari hampir separuh menjadi kurang dari satu dari sepuluh, dan menurut undang-undang baru Britania Raya, tidak ada toko yang boleh menjual rokok kepada siapa pun kelahiran 2009 atau sesudahnya. Terakhir, video ini menguji alkohol dengan cara yang sama dan melihat apa yang mungkin sudah mulai berubah tanpa larangan apa pun.

Sumber: J. Bhattacharya, C. Gathmann dan G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron dan J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll dan A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook dan Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/what-would-it-take-to-ban-alcohol/

BAB
00:00 Kebijakan yang menyelamatkan nyawa
00:39 Mengapa negara-negara terus menyerah?
01:02 Kampanye Gorbachev
01:33 Minuman rumahan, gula, dan pembersih kaca
02:12 1914: Rusia melarang vodka
02:28 Prohibition di Amerika
03:05 Islandia, Spanyol, dan ikan
03:25 Pemungutan suara di Swedia, 1922
03:37 Bihar
03:52 Tiga tembok yang sama
04:13 Bagaimana jumlah perokok turun
04:30 Generasi yang tak akan pernah boleh membeli rokok
05:08 Bukti saja tidak cukup
05:26 Asap yang merugikan orang lain
06:05 Alkohol diuji dengan cara yang sama
07:42 Apakah larangan tidak ada harapan?
08:11 Sesuatu mungkin sudah mulai
08:52 Rusia: lebih sedikit minum, tanpa larangan
09:13 Jadi, apa yang dibutuhkan?

KREDIT GAMBAR
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
melalui Wikimedia Commons
Lisensi: creativecommons.org/licenses/by-sa/4.0
Semua gambar arsip lainnya berada dalam domain publik.
```

---

## Italiano (`it`)

```
Cosa servirebbe per vietare l'alcol?
```

```
Nel 1985 l'Unione Sovietica decise che la sua popolazione beveva decisamente troppo, e fece qualcosa. Negli anni seguenti, secondo stime successive, più di un milione di morti semplicemente non avvennero. Tre anni dopo la campagna fu abbandonata. I paesi hanno provato più e più volte a far smettere la gente di bere, e quasi ogni volta hanno rinunciato. Allora, cosa servirebbe davvero per vietare l'alcol? E potrebbe mai succedere sul serio?

Questo video ripercorre i divieti che sono arrivati e poi spariti: la campagna di Gorbačëv, il divieto della vodka nell'Impero russo nel 1914, il Proibizionismo americano, il divieto islandese della birra forte, durato fino al 1989, il voto svedese del 1922 e lo stato indiano del Bihar. Poi passa al tabacco: tra gli adulti britannici i fumatori sono scesi da quasi la metà a meno di uno su dieci, e con una nuova legge del Regno Unito nessun negozio potrà mai vendere sigarette a chi è nato nel 2009 o dopo. Infine mette l'alcol alla stessa prova e guarda che cosa potrebbe già cambiare, senza alcun divieto.

Fonti: J. Bhattacharya, C. Gathmann e G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron e J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll e A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook e Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/what-would-it-take-to-ban-alcohol/

CAPITOLI
00:00 Una politica che salvò vite
00:39 Perché i paesi finiscono per rinunciare?
01:02 La campagna di Gorbačëv
01:33 Distillati in casa, zucchero e detergente per vetri
02:12 1914: la Russia vieta la vodka
02:28 Il Proibizionismo americano
03:05 Islanda, Spagna e pesce
03:25 Il voto svedese del 1922
03:37 Il Bihar
03:52 Gli stessi tre ostacoli
04:13 Come sono calati i fumatori
04:30 Una generazione a cui non si venderanno mai sigarette
05:08 Le prove non bastavano
05:26 Un fumo che danneggia gli altri
06:05 L'alcol alla stessa prova
07:42 Un divieto è senza speranza?
08:11 Qualcosa potrebbe essere già iniziato
08:52 Russia: si beve meno, senza divieti
09:13 Allora, cosa servirebbe?

CREDITI DELLE IMMAGINI
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
tramite Wikimedia Commons
Licenza: creativecommons.org/licenses/by-sa/4.0
Tutte le altre immagini d'archivio sono di pubblico dominio.
```

---

## Deutsch (`de`)

```
Was wäre nötig, um Alkohol zu verbieten?
```

```
1985 beschloss die Sowjetunion, dass ihre Bevölkerung viel zu viel trank, und unternahm etwas dagegen. In den folgenden Jahren fanden späteren Schätzungen zufolge mehr als eine Million Todesfälle einfach nicht statt. Drei Jahre später wurde die Kampagne fallen gelassen. Immer wieder haben Länder versucht, die Menschen vom Trinken abzubringen, und fast jedes Mal haben sie aufgegeben. Was wäre also wirklich nötig, um Alkohol zu verbieten? Und könnte das je tatsächlich passieren?

Dieses Video verfolgt Verbote, die kamen und wieder gingen: Gorbatschows Kampagne, das Wodkaverbot im Russischen Kaiserreich von 1914, die amerikanische Prohibition, Islands Bierverbot, das bis 1989 galt, die schwedische Abstimmung von 1922 und den indischen Bundesstaat Bihar. Dann geht es um Tabak: Unter britischen Erwachsenen sank der Anteil der Raucher von fast der Hälfte auf weniger als jeden Zehnten, und nach einem neuen britischen Gesetz darf kein Laden jemals Zigaretten an Menschen verkaufen, die 2009 oder später geboren sind. Zum Schluss muss Alkohol denselben Test bestehen, und das Video zeigt, was sich vielleicht schon ändert, ganz ohne Verbot.

Quellen: J. Bhattacharya, C. Gathmann und G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron und J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll und A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook und Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/what-would-it-take-to-ban-alcohol/

KAPITEL
00:00 Eine Politik, die Leben rettete
00:39 Warum geben Länder immer wieder auf?
01:02 Gorbatschows Kampagne
01:33 Selbstgebranntes, Zucker und Glasreiniger
02:12 1914: Russland verbietet Wodka
02:28 Die amerikanische Prohibition
03:05 Island, Spanien und Fisch
03:25 Schwedens Abstimmung von 1922
03:37 Bihar
03:52 Dieselben drei Wände
04:13 Wie das Rauchen zurückging
04:30 Eine Generation, der nie Zigaretten verkauft werden
05:08 Beweise reichten nicht
05:26 Rauch, der anderen schadet
06:05 Alkohol im selben Test
07:42 Ist ein Verbot hoffnungslos?
08:11 Vielleicht beginnt es schon
08:52 Russland: weniger Alkohol, kein Verbot
09:13 Was wäre also nötig?

BILDNACHWEISE
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
über Wikimedia Commons
Lizenz: creativecommons.org/licenses/by-sa/4.0
Alle übrigen Archivbilder sind gemeinfrei.
```

---

## Polski (`pl`)

```
Czego trzeba, żeby zakazać alkoholu?
```

```
W 1985 roku Związek Radziecki uznał, że jego obywatele piją o wiele za dużo, i coś z tym zrobił. W kolejnych latach, według późniejszych szacunków, ponad milion zgonów po prostu nie nastąpiło. Trzy lata później z kampanii zrezygnowano. Kraje raz za razem próbowały powstrzymać ludzi od picia i niemal za każdym razem się poddawały. Czego więc tak naprawdę trzeba, żeby zakazać alkoholu? I czy to w ogóle mogłoby się kiedyś udać?

Ten film śledzi zakazy, które przyszły i odeszły: kampanię Gorbaczowa, zakaz wódki w Imperium Rosyjskim z 1914 roku, amerykańską prohibicję, islandzki zakaz mocnego piwa, który obowiązywał do 1989 roku, szwedzkie głosowanie z 1922 roku i indyjski stan Bihar. Potem przechodzi do tytoniu: wśród dorosłych Brytyjczyków odsetek palaczy spadł z prawie połowy do mniej niż jednej dziesiątej, a zgodnie z nową ustawą w Wielkiej Brytanii żaden sklep nigdy nie będzie mógł sprzedać papierosów nikomu urodzonemu w 2009 roku lub później. Na koniec poddaje alkohol temu samemu testowi i przygląda się temu, co być może już się zmienia, bez żadnego zakazu.

Źródła: J. Bhattacharya, C. Gathmann i G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron i J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll i A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook i Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/what-would-it-take-to-ban-alcohol/

ROZDZIAŁY
00:00 Polityka, która ratowała życie
00:39 Dlaczego kraje wciąż się poddają?
01:02 Kampania Gorbaczowa
01:33 Bimber, cukier i płyn do szyb
02:12 1914: Rosja zakazuje wódki
02:28 Amerykańska prohibicja
03:05 Islandia, Hiszpania i ryby
03:25 Szwedzkie głosowanie z 1922 roku
03:37 Bihar
03:52 Te same trzy przeszkody
04:13 Jak spadło palenie
04:30 Pokolenie, któremu nikt nie sprzeda papierosów
05:08 Dowody nie wystarczyły
05:26 Dym, który szkodzi innym
06:05 Alkohol w tym samym teście
07:42 Czy zakaz jest beznadziejny?
08:11 Coś być może już się zaczyna
08:52 Rosja: mniej picia, bez zakazu
09:13 Czego więc trzeba?

ŹRÓDŁA ZDJĘĆ
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
z Wikimedia Commons
Licencja: creativecommons.org/licenses/by-sa/4.0
Wszystkie pozostałe zdjęcia archiwalne są w domenie publicznej.
```

---

## Português (Brasil) (`pt-BR`)

```
O que seria preciso para proibir o álcool?
```

```
Em 1985, a União Soviética decidiu que sua população estava bebendo demais e fez alguma coisa a respeito. Nos anos seguintes, segundo estimativas posteriores, mais de um milhão de mortes simplesmente não aconteceram. Três anos depois, a campanha foi abandonada. Países tentaram fazer as pessoas pararem de beber várias e várias vezes, e quase sempre desistiram. Então, o que seria preciso de verdade para proibir o álcool? E será que isso poderia mesmo acontecer?

Este vídeo acompanha proibições que vieram e foram embora: a campanha de Gorbachev, a proibição da vodca no Império Russo em 1914, a Lei Seca americana, a proibição da cerveja forte na Islândia, que durou até 1989, a votação sueca de 1922 e o estado indiano de Bihar. Depois, passa para o tabaco: entre os adultos britânicos, a proporção de fumantes caiu de quase metade para menos de um em cada dez, e por uma nova lei do Reino Unido, nenhuma loja vai poder, nunca, vender cigarros para quem nasceu em 2009 ou depois. Por fim, submete o álcool ao mesmo teste e mostra o que talvez já esteja mudando, sem proibição nenhuma.

Fontes: J. Bhattacharya, C. Gathmann e G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron e J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll e A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook e Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/what-would-it-take-to-ban-alcohol/

CAPÍTULOS
00:00 Uma política que salvou vidas
00:39 Por que os países sempre desistem?
01:02 A campanha de Gorbachev
01:33 Bebida caseira, açúcar e limpa-vidros
02:12 1914: a Rússia proíbe a vodca
02:28 A Lei Seca americana
03:05 Islândia, Espanha e peixe
03:25 A votação sueca de 1922
03:37 Bihar
03:52 Os mesmos três muros
04:13 Como o tabagismo caiu
04:30 Uma geração a quem nunca vão vender cigarros
05:08 A prova não bastou
05:26 Fumaça que prejudica os outros
06:05 O álcool no mesmo teste
07:42 Proibir é causa perdida?
08:11 Algo talvez já esteja começando
08:52 Rússia: menos bebida, sem proibição
09:13 Então, o que seria preciso?

CRÉDITOS DAS IMAGENS
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
via Wikimedia Commons
Licença: creativecommons.org/licenses/by-sa/4.0
Todas as demais imagens de arquivo estão em domínio público.
```

---

## Türkçe (`tr`)

```
Alkolü yasaklamak için ne gerekirdi?
```

```
1985'te Sovyetler Birliği, halkının çok fazla içtiğine karar verdi ve bu konuda harekete geçti. Sonraki birkaç yılda, sonradan yapılan tahminlere göre, bir milyondan fazla ölüm hiç yaşanmadı. Üç yıl sonra kampanyadan vazgeçildi. Ülkeler insanların içmesini engellemeyi defalarca denedi ve neredeyse her seferinde pes etti. Peki alkolü yasaklamak için gerçekte ne gerekirdi? Ve bu gerçekten bir gün olabilir mi?

Bu video gelip giden yasakların izini sürüyor: Gorbaçov'un kampanyası, Rus İmparatorluğu'nun 1914'teki votka yasağı, Amerika'daki içki yasağı, İzlanda'da 1989'a kadar süren yüksek alkollü bira yasağı, İsveç'in 1922'deki oylaması ve Hindistan'ın Bihar eyaleti. Ardından tütüne geçiyor: Britanyalı yetişkinler arasında sigara içenlerin oranı neredeyse yarıdan onda birin altına düştü ve Birleşik Krallık'taki yeni bir yasaya göre hiçbir dükkân 2009'da ya da sonra doğan hiç kimseye asla sigara satamayacak. Son olarak alkolü aynı sınavdan geçiriyor ve hiçbir yasak olmadan nelerin şimdiden değişiyor olabileceğine bakıyor.

Kaynaklar: J. Bhattacharya, C. Gathmann ve G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron ve J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll ve A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook ve Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/what-would-it-take-to-ban-alcohol/

BÖLÜMLER
00:00 Hayat kurtaran bir politika
00:39 Ülkeler neden hep vazgeçiyor?
01:02 Gorbaçov'un kampanyası
01:33 Ev yapımı içki, şeker ve cam temizleyici
02:12 1914: Rusya votkayı yasaklıyor
02:28 Amerika'da içki yasağı
03:05 İzlanda, İspanya ve balık
03:25 İsveç'in 1922 oylaması
03:37 Bihar
03:52 Aynı üç duvar
04:13 Sigara nasıl azaldı
04:30 Kimsenin sigara satamayacağı bir kuşak
05:08 Kanıt yetmedi
05:26 Başkalarına zarar veren duman
06:05 Aynı sınavda alkol
07:42 Yasak umutsuz mu?
08:11 Bir şey şimdiden başlamış olabilir
08:52 Rusya: daha az içki, yasak yok
09:13 Peki ne gerekirdi?

GÖRSEL KAYNAKLARI
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
Wikimedia Commons aracılığıyla
Lisans: creativecommons.org/licenses/by-sa/4.0
Diğer tüm arşiv görselleri kamu malıdır.
```

---

## Українська (`uk`)

```
Що знадобилося б, щоб заборонити алкоголь?
```

```
У 1985 році Радянський Союз вирішив, що його громадяни п'ють надто багато, і взявся за це. За кілька наступних років, за пізнішими оцінками, понад мільйон смертей просто не сталося. Через три роки від кампанії відмовилися. Країни знову і знову намагалися відучити людей пити, і майже щоразу здавалися. То що ж насправді знадобилося б, щоб заборонити алкоголь? І чи могло б це колись справді статися?

Це відео простежує заборони, які приходили й зникали: кампанію Горбачова, заборону горілки в Російській імперії 1914 року, американський сухий закон, ісландську заборону міцного пива, що діяла до 1989 року, шведське голосування 1922 року та індійський штат Біхар. Потім ідеться про тютюн: серед дорослих британців частка курців знизилася майже з половини до менш ніж десятої частини, а за новим законом Великої Британії жодна крамниця ніколи не матиме права продавати сигарети нікому, хто народився у 2009 році чи пізніше. Наостанок відео перевіряє алкоголь тим самим тестом і дивиться, що, можливо, вже змінюється без жодної заборони.

Джерела: J. Bhattacharya, C. Gathmann і G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron і J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll і A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook і Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/what-would-it-take-to-ban-alcohol/

РОЗДІЛИ
00:00 Політика, що рятувала життя
00:39 Чому країни щоразу здаються?
01:02 Кампанія Горбачова
01:33 Самогон, цукор і засіб для вікон
02:12 1914: Росія забороняє горілку
02:28 Американський сухий закон
03:05 Ісландія, Іспанія і риба
03:25 Шведське голосування 1922 року
03:37 Біхар
03:52 Ті самі три стіни
04:13 Як скоротилося куріння
04:30 Покоління, якому ніхто не продасть сигарет
05:08 Доказів було замало
05:26 Дим, що шкодить іншим
06:05 Та сама перевірка для алкоголю
07:42 Чи заборона безнадійна?
08:11 Щось, можливо, вже починається
08:52 Росія: менше пиття, без заборони
09:13 То що ж знадобилося б?

АВТОРИ ЗОБРАЖЕНЬ
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
з Wikimedia Commons
Ліцензія: creativecommons.org/licenses/by-sa/4.0
Усі інші архівні зображення перебувають у суспільному надбанні.
```

---

## Tiếng Việt (`vi`)

```
Cần gì để cấm rượu bia?
```

```
Năm 1985, Liên Xô quyết định rằng người dân của mình uống rượu quá nhiều và đã hành động. Trong vài năm sau đó, theo các ước tính về sau, hơn một triệu ca tử vong đã không xảy ra. Ba năm sau, chiến dịch bị từ bỏ. Các quốc gia đã nhiều lần cố ngăn người dân uống rượu bia, và gần như lần nào họ cũng bỏ cuộc. Vậy thực sự cần những gì để cấm rượu bia? Và liệu điều đó có bao giờ thực sự xảy ra?

Video này điểm lại những lệnh cấm đã đến rồi đi: chiến dịch của Gorbachev, lệnh cấm vodka của Đế quốc Nga năm 1914, thời kỳ cấm rượu ở Mỹ, lệnh cấm bia nặng độ ở Iceland kéo dài đến năm 1989, cuộc bỏ phiếu ở Thụy Điển năm 1922 và bang Bihar của Ấn Độ. Sau đó là thuốc lá: trong số người trưởng thành ở Anh, tỉ lệ hút thuốc đã giảm từ gần một nửa xuống dưới một phần mười, và theo một đạo luật mới của Vương quốc Anh, sẽ không cửa hàng nào được phép bán thuốc lá cho bất kỳ ai sinh từ năm 2009 trở về sau. Cuối cùng, video đặt rượu bia vào cùng phép thử đó và xem điều gì có thể đã bắt đầu thay đổi mà không cần lệnh cấm nào.

Nguồn: J. Bhattacharya, C. Gathmann và G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron và J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll và A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook và Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/what-would-it-take-to-ban-alcohol/

CHƯƠNG
00:00 Một chính sách đã cứu nhiều mạng người
00:39 Vì sao các nước cứ bỏ cuộc?
01:02 Chiến dịch của Gorbachev
01:33 Rượu tự nấu, đường và nước lau kính
02:12 1914: Nga cấm vodka
02:28 Thời kỳ cấm rượu ở Mỹ
03:05 Iceland, Tây Ban Nha và cá
03:25 Cuộc bỏ phiếu ở Thụy Điển năm 1922
03:37 Bihar
03:52 Vẫn ba bức tường ấy
04:13 Thuốc lá đã giảm như thế nào
04:30 Một thế hệ không bao giờ được mua thuốc lá
05:08 Chỉ bằng chứng thôi là chưa đủ
05:26 Khói thuốc gây hại cho người khác
06:05 Rượu bia trước cùng phép thử
07:42 Lệnh cấm có vô vọng không?
08:11 Có thể điều gì đó đã bắt đầu
08:52 Nga: uống ít hơn, không cần lệnh cấm
09:13 Vậy cần gì?

NGUỒN HÌNH ẢNH
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
qua Wikimedia Commons
Giấy phép: creativecommons.org/licenses/by-sa/4.0
Tất cả các hình ảnh lưu trữ khác thuộc phạm vi công cộng.
```

---

## Čeština (`cs`)

```
Co by bylo potřeba k zákazu alkoholu?
```

```
V roce 1985 se Sovětský svaz rozhodl, že jeho lidé pijí až příliš, a začal s tím něco dělat. Během několika dalších let podle pozdějších odhadů zemřelo o víc než milion lidí méně. Po třech letech byla kampaň zastavena. Země se znovu a znovu pokoušely odnaučit lidi pít a skoro pokaždé to vzdaly. Co by tedy doopravdy bylo potřeba, abychom zakázali alkohol? A mohlo by k tomu vůbec někdy dojít?

Video sleduje zákazy, které přišly a zase odešly: Gorbačovovu kampaň, zákaz vodky v Ruském impériu z roku 1914, americkou prohibici, islandský zákaz silného piva, který platil až do roku 1989, švédské hlasování z roku 1922 a indický stát Bihár. Pak se obrací k tabáku: mezi dospělými Brity klesl podíl kuřáků z téměř poloviny pod desetinu a podle nového britského zákona nebude žádný obchod nikdy smět prodat cigarety nikomu, kdo se narodil v roce 2009 nebo později. Nakonec podrobí alkohol stejné zkoušce a ukáže, co se možná už mění, a to bez jakéhokoli zákazu.

Zdroje: J. Bhattacharya, C. Gathmann a G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron a J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll a A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook a Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/what-would-it-take-to-ban-alcohol/

KAPITOLY
00:00 Politika, která zachránila životy
00:39 Proč to země pořád vzdávají?
01:02 Gorbačovova kampaň
01:33 Samohonka, cukr a čistič na okna
02:12 1914: Rusko zakazuje vodku
02:28 Americká prohibice
03:05 Island, Španělsko a ryby
03:25 Švédské hlasování z roku 1922
03:37 Bihár
03:52 Tytéž tři zdi
04:13 Jak ubylo kuřáků
04:30 Generace, které nikdo neprodá cigarety
05:08 Důkaz nestačil
05:26 Kouř, který škodí ostatním
06:05 Alkohol ve stejné zkoušce
07:42 Je zákaz beznadějný?
08:11 Něco možná už začíná
08:52 Rusko: méně pití, žádný zákaz
09:13 Co by tedy bylo potřeba?

ZDROJE OBRÁZKŮ
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
z Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
Všechny ostatní archivní snímky jsou volné dílo.
```

---

## Español (`es`)

```
¿Qué haría falta para prohibir el alcohol?
```

```
En 1985, la Unión Soviética decidió que su gente bebía demasiado e hizo algo al respecto. En los años siguientes, según estimaciones posteriores, más de un millón de muertes simplemente no ocurrieron. Tres años después, la campaña se abandonó. Los países han intentado una y otra vez que la gente deje de beber, y casi siempre han acabado rindiéndose. Entonces, ¿qué haría falta de verdad para prohibir el alcohol? ¿Y podría llegar a pasar algún día?

Este vídeo recorre prohibiciones que llegaron y se fueron: la campaña de Gorbachov, la prohibición del vodka en el Imperio ruso en 1914, la Ley Seca estadounidense, la prohibición islandesa de la cerveza fuerte, que duró hasta 1989, la votación sueca de 1922 y el estado indio de Bihar. Después pasa al tabaco: entre los adultos británicos, la proporción de fumadores pasó de casi la mitad a menos de uno de cada diez, y con una nueva ley del Reino Unido ninguna tienda podrá jamás venderle cigarrillos a nadie nacido en 2009 o después. Por último, somete al alcohol a la misma prueba y mira qué podría estar cambiando ya, sin ninguna prohibición.

Fuentes: J. Bhattacharya, C. Gathmann y G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron y J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll y A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook y Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/what-would-it-take-to-ban-alcohol/

CAPÍTULOS
00:00 Una política que salvó vidas
00:39 ¿Por qué los países siempre se rinden?
01:02 La campaña de Gorbachov
01:33 Aguardiente casero, azúcar y limpiacristales
02:12 1914: Rusia prohíbe el vodka
02:28 La Ley Seca estadounidense
03:05 Islandia, España y el pescado
03:25 La votación sueca de 1922
03:37 Bihar
03:52 Los mismos tres muros
04:13 Cómo cayó el tabaquismo
04:30 Una generación a la que nunca le venderán tabaco
05:08 La evidencia no bastó
05:26 Un humo que daña a los demás
06:05 El alcohol, ante la misma prueba
07:42 ¿Prohibir es una causa perdida?
08:11 Puede que algo ya esté empezando
08:52 Rusia: menos alcohol, sin prohibición
09:13 Entonces, ¿qué haría falta?

CRÉDITOS DE LAS IMÁGENES
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
vía Wikimedia Commons
Licencia: creativecommons.org/licenses/by-sa/4.0
Todas las demás imágenes de archivo son de dominio público.
```

---

## Svenska (`sv`)

```
Vad skulle krävas för att förbjuda alkohol?
```

```
1985 beslutade Sovjetunionen att befolkningen drack alldeles för mycket, och gjorde något åt det. Under de följande åren blev enligt senare uppskattningar mer än en miljon dödsfall helt enkelt aldrig av. Tre år senare övergavs kampanjen. Länder har gång på gång försökt få folk att sluta dricka, och nästan varje gång har de gett upp. Så vad skulle det egentligen krävas för att förbjuda alkohol? Och skulle det någonsin verkligen kunna hända?

Videon följer förbud som kom och gick: Gorbatjovs kampanj, Ryska imperiets vodkaförbud 1914, den amerikanska förbudstiden, Islands förbud mot starköl, som varade till 1989, den svenska folkomröstningen 1922 och den indiska delstaten Bihar. Sedan handlar det om tobak: bland vuxna britter rökte förr nästan hälften, i dag färre än var tionde, och enligt en ny brittisk lag kommer ingen butik någonsin att få sälja cigaretter till någon som är född 2009 eller senare. Till sist får alkoholen gå igenom samma test, och videon visar vad som kanske redan håller på att förändras, helt utan förbud.

Källor: J. Bhattacharya, C. Gathmann och G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron och J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistiska centralbyrån (SCB); R. Doll och A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook och Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/what-would-it-take-to-ban-alcohol/

KAPITEL
00:00 En politik som räddade liv
00:39 Varför ger länder alltid upp?
01:02 Gorbatjovs kampanj
01:33 Hembränt, socker och fönsterputs
02:12 1914: Ryssland förbjuder vodka
02:28 Den amerikanska förbudstiden
03:05 Island, Spanien och fisk
03:25 Folkomröstningen 1922
03:37 Bihar
03:52 Samma tre hinder
04:13 Hur rökningen minskade
04:30 En generation som aldrig får köpa cigaretter
05:08 Bevisen räckte inte
05:26 Rök som skadar andra
06:05 Alkohol i samma test
07:42 Är ett förbud hopplöst?
08:11 Något kan redan vara på gång
08:52 Ryssland: mindre drickande, inget förbud
09:13 Så vad skulle krävas?

BILDKÄLLOR
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
via Wikimedia Commons
Licens: creativecommons.org/licenses/by-sa/4.0
Alla övriga arkivbilder är fria från upphovsrätt (public domain).
```
