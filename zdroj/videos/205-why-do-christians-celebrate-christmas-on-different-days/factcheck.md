# 205 — fact check (scénář 0.3, 2026-12-14)

> **Opravy zapracovány do scénáře 0.4** (viz `notes.md`, „Factcheck 0.3 → script 0.4“). Čísla scén níž jsou podle 0.3 a 0.4 je zachovává.

Stav: ✅ doloženo · ⚠️ doloženo s výhradou / zavádějící dojem · ❌ neprošlo

U každé ⚠️/❌ je **závažnost** (vysoká / střední / nízká) a **navržená oprava**
v angličtině. Nic z toho ještě není ve `script.md` — rozhoduje uživatel.

**Výpočty** (Python, juliánské ↔ gregoriánské přes juliánské číslo dne, dny v týdnu
z JDN mod 7; skript `kal.py` ve scratchpadu sezení, výsledky opsané níž):

| veličina | výsledek |
|---|---|
| juliánský rok − střední tropický rok (365,24219 d) | **11,25 min/rok → 1 den za 128,0 roku** |
| juliánský rok − rok jarní rovnodennosti (365,24237 d) | 10,99 min/rok → 1 den za 131,1 roku |
| gregoriánský rok (365,2425) − střední tropický | 26,8 s/rok → **1 den za ~3 226 let** (Wikipedia s ohledem na zkracování roku: 3 030) |
| gregoriánský − rok jarní rovnodennosti | 11,2 s/rok → **1 den za ~7 700 let** |
| revidovaný juliánský (365 + 218/900 = 365,242222) − střední tropický | 2,8 s/rok → 1 den za ~31 000 let; proti roku rovnodennosti −13,0 s/rok (≈ stejně dobrý jako gregoriánský, opačným směrem) |
| posun 325 → 1582 (1 257 let) | 9,6 až 9,8 dne |
| Řím: jul. 4. 10. 1582 | **čtvrtek**, další den greg. 15. 10. **pátek** ✅ |
| Británie: jul. 2. 9. 1752 | **středa**, další den 14. 9. **čtvrtek** ✅ |
| Petrohrad: jul. 25. 10. 1917 | = greg. **7. 11. 1917** (středa) ✅ |
| Rusko: jul. 31. 1. 1918 | středa → další den greg. **14. 2. 1918** čtvrtek ✅ |
| rozdíl kalendářů | 10 (1582–1700), 11 (od 1700), 12 (od 1800), 13 (od 1900), **14 (od 2100)**, 15 (2200), 16 (2300 i 2400), 17 (2500) |
| přechod 13 → 14 | jul. 28. 2. 2100 = greg. 13. 3. 2100 (13 dní); **jul. 29. 2. 2100 = greg. 14. 3. 2100** (14 dní). Pozor: greg. 1. 3. 2100 = jul. 16. 2. 2100, tedy dvojice „greg. 1. 3. / jul. 29. 2.“ ze zadání neplatí; správně **jul. 29. 2. 2100 = greg. 14. 3. 2100** |
| jul. 25. 12. 2100 | = **greg. 8. 1. 2101** (sobota) ✅ |
| jul. 25. 12. 2025 | = greg. 7. 1. 2026 ✅ |
| revidovaný juliánský × gregoriánský | přestupná století se poprvé liší **2800** (RJ: 2800 mod 900 = 100 → nepřestupný; G: přestupný). 2000 (mod 900 = 200) a 2400 (= 600) přestupné v obou. Shoda od 1. 3. 1600 do 28. 2. 2800 |
| „three days every four hundred years“ | juliánský 100 přestupných let / 400, gregoriánský 97 → 3 ✅ |
| 1517 → 1582 | 65 let ✅ |
| jul. 25. 12. připadne na greg. únor | poprvé **jul. 25. 12. 5300 = greg. 1. 2. 5301** |
| … na greg. březen | poprvé **jul. 25. 12. 9000 = greg. 1. 3. 9001**; na 20. 3. (astronomické jaro) až jul. 11500 |

---

## S01–S06 — háček: Moskva 7. 1., Atény 25. 12.

- **V Moskvě jsou Vánoce 7. ledna, v Aténách 25. prosince** — ✅ Ruská pravoslavná
  církev slaví podle juliánského kalendáře (25. 12. jul. = 7. 1. greg. v letech
  1901–2100); Řecká církev od 10./23. 3. 1924 podle revidovaného juliánského
  (= gregoriánské datum). https://en.wikipedia.org/wiki/Revised_Julian_calendar
- **Obě města jsou pravoslavná, stejná víra, liturgie, svátek** — ✅ obě církve jsou
  v plném společenství, byzantský ritus (liturgie sv. Jana Zlatoústého; liší se jen
  jazykem: církevní slovanština / řečtina).
- **Obě slaví 25. prosince** — ✅ každá podle svého kalendáře.
- **„Moscow just counts with a different calendar“** — ⚠️ **nízká.** Moskva jako
  město i stát počítá gregoriánsky (od 1918, viz S37); jinak počítá jen církev.
  S39 to vyjasní, ale do té doby to může znít, že Rusko má jiný občanský kalendář.
  *Oprava:* „Moscow's church just counts with a different calendar.“
  (nebo „The Russian Church just counts…“)
- **„25 December arrives thirteen days after it does on yours“** — ✅ rozdíl 13 dní
  platí od jul. 29. 2. 1900 do jul. 28. 2. 2100 (výpočet nahoře).
- **„7 January … the same date, reached thirteen days later“** — ✅.

## S07–S08 — otázka

- **„the biggest Orthodox churches still run on a calendar the rest of us dropped
  centuries ago“** — ✅ s poznámkou. Největší církev (ruská) je juliánská, stejně
  jako srbská, gruzínská, UOC (Moskevský patriarchát) a jeruzalémská; dohromady jde
  o většinu pravoslavných. Druhá nejpočetnější samostatná církev (rumunská) je ale
  novokalendářní — kdyby se někdo v komentářích přel, „most Orthodox Christians“ je
  nenapadnutelné. Západ přešel 1582–1752, takže „centuries ago“ sedí.
- **Některé církve, které přešly, drží jednu nohu ve starém** — ✅ Velikonoce podle
  juliánské paschálie (S52).

## S09–S13 — juliánský kalendář a jeho chyba

- **Kalendář Julia Caesara, začal 45 př. n. l.** — ✅ platnost od 1. 1. 45 př. n. l.
  (reforma vyhlášena 46 př. n. l., „rok zmatku“). Pozn.: kněží zpočátku vkládali
  přestupný den každý třetí rok; Augustus to srovnal (správný cyklus od 8 n. l.,
  podle některých 4 n. l.). Pravidlo samo bylo „každý čtvrtý rok“, takže formulace
  „the rule was simple“ obstojí. https://en.wikipedia.org/wiki/Julian_calendar
- **365 dní, každý čtvrtý rok +1, průměr 365¼** — ✅.
- **Rok ročních období je kratší o ~11 minut** — ✅ 11,25 min proti střednímu
  tropickému roku, 10,99 min proti roku jarní rovnodennosti (výpočet).
- **Den za 128 let** — ✅ 128,0 roku (proti roku rovnodennosti 131). Wikipedia,
  Gregorian calendar: „the 1 day in 128 years error of the Julian calendar“.
- **„every 128 years, spring arrives one calendar day earlier“** — ✅ (jarní
  rovnodennost připadá na dřívější datum; přesněji ~131 let, rozdíl zanedbatelný).

## S14–S18 — Velikonoce, Nikaia, 21. březen

- **„In 325, the Council of Nicaea pushed for all Christians to celebrate Easter
  together.“** — ✅ **přesně to koncil rozhodl.** Primární doklady:
  Konstantinův dopis po koncilu (Eusebius, *Vita Constantini* III.18–19):
  „this feast ought to be kept by all and in every place on one and the same day“
  a zároveň nezávisle na židovském výpočtu („nothing in common with the … Jewish
  crowd“) — https://www.newadvent.org/fathers/25023.htm ; synodální list
  Alexandrijským (Sókratés, *Hist. eccl.* I.9): bratři na Východě, kteří slavili
  „when the Jews did, will henceforth conform to the Romans and to us“ —
  https://www.newadvent.org/fathers/26011.htm . Kánony koncilu žádné výpočetní
  pravidlo neobsahují; konkrétní výpočet (alexandrijský computus, 19letý cyklus,
  21. 3.) se ustálil až později (na Západě přes Dionysia Exigua 525 a Bedu).
  Scénář to správně netvrdí.
- **„And Easter falls on the Sunday after the first full moon of spring.“** — ⚠️
  **nízká.** Jako popis *záměru* je to standardní a přijatelné zjednodušení
  (Velikonoce = neděle **po** úplňku, takže připadne-li úplněk na neděli, slaví se
  o týden později — „after“ je správně). Dvě výhrady:
  1. Počítá se **církevní (tabulkový) úplněk** — 14. den lunárního měsíce podle
     tabulek — připadající **na 21. 3. nebo po něm**, ne astronomický úplněk po
     skutečné rovnodennosti (Wikipedia, Gregorian calendar: „Sunday after the
     ecclesiastical full moon on or after 21 March“). U gregoriánských Velikonoc
     se to liší o den dva, zřídka.
  2. **Pro pravoslavné Velikonoce dnes to astronomicky neplatí:** juliánský 21. 3.
     = greg. 3. 4. a juliánské lunární tabulky jsou ~4–5 dní pozadu, takže
     pravoslavné Velikonoce často připadnou až po **druhém** jarním úplňku (2024:
     rovnodennost 20. 3., úplňky 25. 3. a 23. 4., pravoslavné Velikonoce 5. 5.).
     Přítomný čas „falls“ to svádí číst jako dnešní pravidlo pro všechny.
  *Oprava (volitelná):* „And Easter was meant to fall on the Sunday after the first
  full moon of spring.“ — záměr, ne mechanika; zbaví se obou výhrad.
- **„The Church fixed the start of spring, the equinox, on 21 March.“** — ✅
  21. 3. jako pevná církevní rovnodennost alexandrijského výpočtu. Sama bula *Inter
  gravissimas* (1582) ji připisuje otcům Nikaie („placed by the fathers of the
  Council of Nicaea at the twelfth day before the Kalends of April“), historicky
  to ale z aktů koncilu doložit nejde — proto je dobře, že scénář říká „the
  Church“, ne „the council“. https://en.wikisource.org/wiki/Translation:Inter_gravissimas
- **„by the 1500s, the real equinox was arriving around 11 March on the calendar.
  Ten days early.“** — ✅ výpočet: posun 325→1582 = 9,6–9,8 dne; rovnodennost
  v roce 325 ≈ 20.–21. 3. jul. → v 1582 ≈ 10.–11. 3. Wikipedia: „10 or 11 March“;
  bula: „receded by about ten days since the Council of Nicaea“. „In the 1500s“
  sedí (11. 3. přibližně od 1450, 10. 3. kolem 1580).
- **„Easter … was slowly sliding out of the season it belonged to.“** — ⚠️
  **střední (zavádějící dojem).** Velikonoce z jara nevyklouzávaly. Protože
  kalendář zaostával za Sluncem, připadal 21. 3. jul. ~10 dní *po* skutečné
  rovnodennosti, takže Velikonoce se posouvaly **hlouběji do jara** (pozdější
  hranice 25. 4. jul. = astronomicky ~5. 5.), ne z něj ven. Vadilo, že se
  vzdalovaly od rovnodennosti, ke které je pravidlo vázané, a že lunární tabulky
  byly ~4 dny vedle skutečného Měsíce (Wikipedia, Gregorian calendar). Mimo jaro by
  se Velikonoce dostaly až za tisíce let. Divák si odnese „Velikonoce by brzy byly
  v zimě/létě“, což neplatí.
  *Oprava:* „Easter, the biggest feast of the year, was slowly drifting away from
  the equinox it was tied to.“

## S19–S24 — gregoriánská reforma

- **1582, Řehoř XIII.** — ✅ bula *Inter gravissimas*, 24. 2. 1582.
- **„fixed it in two moves“** — ⚠️ **nízká.** Bula má složky **tři**: vypuštění
  10 dní, nové pravidlo přestupných století a **nové lunární tabulky (epakty)**
  místo zlatého čísla — „the golden number is to be removed from the calendar and in
  its place is to be substituted a cycle of epacts“ (Wikisource, odkaz výš). Pro
  sluneční kalendář jsou to dva kroky, ale „it“ v S19 odkazuje na Velikonoce, a ty
  opravovaly hlavně epakty. Divák to nepozná a nikomu to neublíží.
  *Oprava (volitelná):* „In 1582, Pope Gregory XIII fixed the calendar in two
  moves.“
- **Vypuštěno 10 dní, v Římě po čtvrtku 4. 10. 1582 pátek 15. 10.** — ✅ výpočet
  (čt/pá) i bula („ten days shall be removed from the month of October of the year
  1582“); Wikipedia: „Thursday 4 October 1582 was followed by Friday 15 October
  1582“. Totéž Španělsko, Portugalsko, Polsko-Litva, italské státy.
- **Roky končící 00 nejsou přestupné, leda dělitelné 400; 1600 a 2000 ano,
  1700/1800/1900 ne** — ✅ bula: „only every fourth centurial year shall be
  bissextile“.
- **„That trims three days every four hundred years.“** — ✅ 100 − 97 = 3.
- **„the new calendar now drifts by about a day in three thousand years“** — ⚠️
  **nízká.** Proti střednímu tropickému roku sedí (výpočet 3 226 let; Wikipedia
  „about one day per 3,030 years“). Reforma ale cílila na **jarní rovnodennost**
  (21. 3.) a proti roku jarní rovnodennosti je chyba jen ~1 den za **7 700 let**
  (Wikipedia: „closer to 1 day every 7,700 years“). Číslo 3 000 je tedy
  pesimistické pro to, o co v příběhu jde; navíc se oba roky v čase mění.
  *Oprava:* „And the new calendar now drifts by less than a day in three thousand
  years.“ (platí pro obě definice)
- **„the calendar almost the whole world uses today“** — ✅ jako občanský kalendář;
  výjimky jsou Írán, Afghánistán (solární hidžra), Etiopie, Nepál.

## S25–S29 — přijetí na Západě

- **„It was an order from the Pope.“** — ✅ papežská bula („we direct and ordain“,
  „we decree“). Pozn.: bula zavazovala církev; státy ji zaváděly vlastními dekrety.
- **Rozkol před 65 lety** — ✅ 1517 (Lutherovy teze) → 1582 = 65 let.
- **„Catholic countries switched within months.“** — ⚠️ **nízká.** Španělsko,
  Portugalsko, Polsko-Litva, italské státy říjen 1582, Francie prosinec 1582
  (9. → 20. 12.), katolické Nizozemí prosinec 1582/leden 1583; ale Rakousko
  a Bavorsko až v říjnu 1583 (rok), katolické švýcarské kantony 1584, Uhry
  1587 (pět let). https://en.wikipedia.org/wiki/List_of_adoption_dates_of_the_Gregorian_calendar_by_country
  *Oprava:* „Most Catholic countries switched within months.“ nebo „Catholic
  countries switched within a year or two.“
- **„Most Protestant German states switched in 1700.“** — ✅ po neděli 18. 2. 1700
  pondělí 1. 3. 1700 („verbesserter Kalender“). Pozn.: Velikonoce počítaly
  astronomicky jinak než gregoriánsky až do 1775/76 — ve scénáři není.
- **Británie až 1752, po středě 2. 9. čtvrtek 14. 9.** — ✅ výpočet dnů v týdnu;
  Calendar (New Style) Act 1750. Týkalo se i kolonií.
- **Rozdíl 11 dní, protože 1700 byl přestupný jen v juliánském** — ✅ výpočet.

## S30–S34 — pravoslaví reformu odmítlo

- **„They didn't answer to Rome“** — ✅.
- **„the Easter rules came from Nicaea, a council they shared“** — ⚠️ **nízká až
  střední (rozpor se S15).** Scénář v S15 záměrně zmírnil Nikaiu na „pushed for …
  together“ (protože pravidla výpočtu se ustálila později), a tady to vrací
  v plné síle. Že pravidla „pocházejí z Nikaie“, je pravoslavné (i katolické —
  viz bula) **přesvědčení**, historicky doložený je jen princip společného data
  a odpoutání od židovského výpočtu. Pro argument scény („nebylo to papežovo
  rozhodnutí“) stačí přesvědčení.
  *Oprava:* „and they saw the Easter rules as coming from Nicaea, a council they
  shared.“
- **„Rewriting them was not a Pope's call to make.“** — ✅ jako postoj pravoslaví.
- **„In Constantinople, Patriarch Jeremias II turned the reform down.“** — ✅
  Jeremiáš II. Tranos (anglicky obvykle **Jeremias II**, také Jeremiah II; obojí
  správně). Wikipedia: „From 1580 to 1583 there were contacts between Jeremias II
  and envoys of the Pope in regard to the introduction in Greece of the Gregorian
  calendar … the final position of Jeremias II was negative.“
  https://en.wikipedia.org/wiki/Jeremias_II_of_Constantinople . Synod
  v Konstantinopoli (listopad 1583, se Silvestrem Alexandrijským a Sofroniem
  Jeruzalémským) reformu odmítl; nezveřejněný sigillion Jeremiáše II. a Silvestra
  o kalendářní reformě z kodexu EBE 2347 vydal *Byzantinische Zeitschrift* 2014
  (doi 10.1515/bz-2014-0010). **Tzv. „Sigillion 1583“** (s anathematy) má spornou
  autenticitu (OrthodoxWiki ho označuje za padělek z r. 1858:
  https://orthodoxwiki.org/Sigillion_of_1583) — scénář ho správně nezmiňuje.
- **„for more than three centuries, the Orthodox world simply kept counting the
  old way“** — ✅ s poznámkou / ⚠️ **nízká.** Liturgicky platí 1582 → ~1920, tedy
  338+ let, a i pravoslavní ve státech, které přešly občansky (Habsburská monarchie,
  Polsko-Litva — kde gregoriánský kalendář pro pravoslavné vyvolal odpor, Benátky),
  slavili po starém. Výjimky přišly až těsně před 1923:
  **Estonská církev dostala od ruského synodu 1920 povolení užívat gregoriánský
  kalendář a Finská pravoslavná církev přešla v říjnu 1921 na gregoriánský
  kalendář včetně Velikonoc** (https://www.johnsanidopoulos.com/2013/06/the-date-of-orthodox-easter-in-finland.html ;
  Wikipedia, Revised Julian: Finsko a Estonsko přijaly gregoriánský vč.
  Velikonoc, Estonsko se 1945 vrátilo). Občansky přešly pravoslavné státy dřív
  (Bulharsko 1916, Rusko 1918, Rumunsko a Srbsko/Jugoslávie 1919, Řecko 1923),
  ale církve ne. „More than three centuries“ tím neruší; jen S42 („In 1923, some
  Orthodox churches tried…“) vyzní jako úplně první změna, což o dva roky neplatí.
  Zavádějící dojem zanedbatelný. *Oprava netřeba;* kdyby se chtělo pojistit:
  „for more than three centuries, almost the whole Orthodox world kept counting
  the old way.“
- **Rozdíl 10 → 11 (1700) → 12 (1800) → 13 (1900)** — ✅ výpočet.

## S35–S41 — Rusko

- **Rusko žilo na juliánském kalendáři do 20. století** — ✅ do února 1918.
- **Říjnová revoluce v listopadu: v Petrohradě 25. 10., gregoriánsky 7. 11.** — ✅
  výpočet (25. 10. 1917 jul. = st 7. 11. 1917 greg.). Petrograd (jméno 1914–1924)
  správně.
- **1918 sovětská vláda přešla, po 31. 1. následoval 14. 2.** — ✅ dekret
  Sovnarkomu z 24. 1. (jul.) / 26. 1. 1918; středa 31. 1. → čtvrtek 14. 2. 1918
  (výpočet). https://en.wikipedia.org/wiki/Adoption_of_the_Gregorian_calendar
- **„The Russian Church refused.“** — ⚠️ **nízká.** Pro rok 1918 pravda (Místní
  sněm 1917–18 zůstal u juliánského). Ale v říjnu 1923 patriarcha Tichon pod
  tlakem režimu nový styl **přijal** (15. 10. 1923) a **po 24 dnech** rozhodnutí
  zrušil kvůli odporu duchovenstva a věřících; obnovencká (renovacionistická)
  církev ho zavedla už v červnu 1923. Wikipedia, Revised Julian: „On 15 October
  1923 [Tikhon] accepted the new calendar … reverted 24 days later“;
  Tichonovo nařízení o odložení: https://www.azbyka.ru/otechnik/Tihon_Belavin/rasporjazhenie-patriarha-tihona-ob-vremennom-otlozhenii-postanovlenija-o-vvedenii-v-tserkovnoe-upotreblenie-novogo-kalendarnogo-stilja/ .
  Věta je v kontextu 1918 přesná a epizoda je odbočka; dobré mít ji tady pro
  komentáře. *Oprava netřeba.* (Kdyby: „The Russian Church refused, and apart from
  a few weeks in 1923, it still does.“)
- **Rusko má dva kalendáře: státní a církevní** — ✅.
- **Vánoce zůstaly na 25. 12. církevního kalendáře = 7. 1. státního** — ✅
  (od 1918 do 2100).
- **To jsou dnešní moskevské Vánoce** — ✅.

## S42–S50 — kongres 1923, revidovaný juliánský kalendář

- **„In 1923, some Orthodox churches tried to fix the problem themselves.“** — ✅
  Všepravoslavný kongres v Konstantinopoli 10. 5. – 8. 6. 1923, svolal ekumenický
  patriarcha Meletios IV. (Metaxakis). Účast: Konstantinopol, Řecko, Kypr, Srbsko
  (Království SHS), Rumunsko; za Rusy jen emigrantští arcibiskupové (Anastasij
  Gribanovskij, Alexandr Nemolovskij), Moskevský patriarchát ne. Alexandrie, Antiochie
  a Jeruzalém se neúčastnily (Wikipedia: „did not take part in its work“).
  https://en.wikipedia.org/wiki/Council_of_Constantinople_(1923) — „some“ je
  přesné.
- **Kongres přijal návrh srbského vědce Milutina Milankoviće** — ✅ Milanković
  (nar. 1879 v Dalji, tehdy Rakousko-Uhersko, dnes Chorvatsko, v srbské rodině;
  profesor nebeské mechaniky v Bělehradě) byl členem srbské delegace; přijata jeho
  úprava návrhu Maksima Trpkoviće, protože oddalovala rozchod s gregoriánským
  kalendářem nejdéle. Dimitrijević, *JAHH* 11 (2008):
  https://old.narit.or.th/files/JAHH/2008JAHHvol11/2008JAHH...11...50D.pdf ;
  Wikipedia, Revised Julian. „Serbian scientist“ je přesné (astronom, geofyzik,
  matematik).
- **Revidovaný juliánský, jiná pravidla přestupnosti** — ✅ sekulární roky
  přestupné jen se zbytkem 200 nebo 600 po dělení 900.
- **„even more accurate than the Gregorian calendar“** — ⚠️ **nízká.** Proti
  střednímu tropickému roku ano (2,8 s/rok proti 26,8 s/rok — výpočet; Wikipedia:
  „within about two seconds of the mean tropical year“). Proti roku jarní
  rovnodennosti, na kterou se Velikonoce vážou, jsou oba zhruba stejně přesné
  (RJ −13 s, G +11 s). Standardní tvrzení literatury, oprava není nutná.
  *Oprava (volitelná):* „and, on paper, even more accurate than the Gregorian
  calendar.“
- **„on purpose, it matches the Gregorian calendar date for date until the year
  2800“** — ✅ výpočet: první rozdílné přestupné století 2800 (rozchod po
  28. 2. 2800). „On purpose“: zbytky 200/600 byly zvolené tak, aby 2000 a 2400
  zůstaly přestupné (Wikipedia: Milankovićova verze přijata, „because it delayed
  divergence … longest“).
- **„it's the Gregorian calendar in all but name. And it isn't Rome's.“** — ✅
  (do 2800; Velikonoce řeší S52).
- **„Constantinople took it. Over the next years, so did Greece, Romania, Cyprus and
  several others.“** — ✅ Konstantinopol, Řecko a Kypr 10./23. 3. 1924, Rumunsko
  říjen 1924, Polsko 1924 (2014 zpět), Alexandrie a Antiochie 1928, Albánie 1937,
  Bulharsko 1968, OCA (kromě Aljašky). Wikipedia, Revised Julian. Drobnost:
  Řecko přešlo týž den jako Konstantinopol, ne „over the next years“ — seznam jako
  celek ale probíhá 1924–1968, takže formulace obstojí.
- **„Moscow didn't. Neither did Serbia, Georgia, Jerusalem, or the monasteries of
  Mount Athos.“** — ✅ Wikipedia, Revised Julian: juliánský drží Jeruzalém,
  gruzínská, srbská, ruská (a makedonská) církev a kláštery na Athosu. Ironie, že
  Srbsko nepřijalo kalendář srbského vědce, je skutečná.
- **„Athens on 25 December. Moscow on 7 January.“** — ✅.
- **Řečtí starokalendáristé, vlastní církve, existují dodnes** — ✅ odpor od 1924,
  vlastní hierarchie od 1935, dnes několik synodů GOC.
  https://en.wikipedia.org/wiki/Old_Calendarists

## S51–S54 — Vánoce podle nového, Velikonoce podle starého

- **Novokalendářní církve: Vánoce podle nového, Velikonoce podle starého** — ✅
  Wikipedia, Revised Julian: „All Eastern Orthodox churches still use the Julian
  calendar to determine Easter, except the Finnish Orthodox Church“.
- **„That way, most Orthodox churches still celebrate Easter together“** — ✅.
- **„Finland is the main exception. Its church uses the Gregorian Easter.“** — ⚠️
  **nízká.** Finsko je dnes **jediná** výjimka: „The Finnish Church is the only
  Orthodox Church in the world to date Pascha according to the Gregorian
  Paschalion“ (https://orthochristian.com/157576.html — v listopadu 2023 místní sněm
  návrh na návrat k pravoslavnému datu zamítl 31 : 4). Estonsko slavilo gregoriánské
  Velikonoce 1923–1945, dnes ne. „Main“ naznačuje další, menší výjimky, které
  nejsou. Formulace není nepravdivá, jen nepřesná.
  *Oprava:* „Finland is the one exception. Its church uses the Gregorian Easter.“
- **Jedna církev, dva kalendáře (pevný svátek / pohyblivý)** — ✅.

## S55–S60 — Ukrajina 2023

- **OCU přešla na revidovaný juliánský kalendář** — ✅ rozhodnutí biskupského
  sněmu 24. 5. 2023 (53 biskupů, 1 proti, 1 se zdržel), potvrzeno Místním sněmem
  27. 7. 2023, platnost **od 1. 9. 2023** (začátek církevního roku); Velikonoce dál
  podle juliánské paschálie; farnosti a kláštery smějí zůstat u starého.
  https://www.ukrainianworldcongress.org/away-from-moscow-orthodox-church-of-ukraine-switches-to-new-calendar/ ;
  https://kyivindependent.com/orthodox-church-of-ukraine-to-switch-to-revised-julian-calendar-celebrate-christmas-on-dec-25/
- **„So did Ukraine's Greek Catholics“** — ✅ synod UGCC, oznámeno 6. 2. 2023
  (Šev­čuk), platnost od 1. 9. 2023, pevné svátky nově, Velikonoce po starém;
  výjimky pro farnosti do 2025.
  https://www.vaticannews.va/en/church/news/2023-02/ukrainian-greek-catholics-to-celebrate-christmas-on-december-25.html
- **Stát přesunul svátek ze 7. 1. na 25. 12.** — ✅ zákon (návrh č. 9461, Rada
  14. 7. 2023), Zelenskyj podepsal **28. 7. 2023**; 7. 1. přestal být státním
  svátkem. https://www.rferl.org/a/ukraine-christmas-day-moved-zelenskiy-russian-orthodox/32525650.html ;
  https://kyivindependent.com/zelensky-signs-law/ . (Za stanného práva se volné dny
  za svátky neposkytují — ve scénáři není, netřeba.)
- **„In the middle of a war with Russia, the change was also a way of stepping away
  from Moscow.“** — ✅ **přímo doloženo za stát:** důvodová zpráva zákona uvádí
  cíl „**abandon the Russian heritage**“, včetně „**imposing the celebration of
  Christmas**“ na 7. ledna (RFE/RL, odkaz výš). Za církve: metropolita Simeon
  (OCU) na sněmu: kdo zůstane u starého kalendáře, „will be a little bit on the
  **Moscow calendar**“ (UWC, odkaz výš); Epifanij sám Moskvu výslovně nejmenoval
  — změnu přirovnal k ukrajinštině v bohoslužbě a autokefalii „instead of centuries
  of subordination“ a k dlouhodobému přání slavit s ostatními církvemi. UGCC
  oficiálně zdůrazňovala spíš sjednocení s Konstantinopolí a Římem; zpravodajství
  (Reuters, AP, RFE/RL) to rámuje jako odklon od Ruska. „Also“ ve scénáři správně
  nechává prostor pro jiné důvody.
- **„Not every parish followed. Many Ukrainians still celebrate on 7 January.“**
  — ✅ UOC (dříve Moskevský patriarchát) zůstala u 7. 1. a slaví ho dál (Reuters,
  prosinec 2023, „Christmas joy and anger for rival Orthodox churches in historic Kyiv
  monastery“: https://www.devdiscourse.com/article/politics/2312284-update-1-christmas-joy-and-anger-for-rival-orthodox-churches-in-historic-kyiv-monastery);
  i OCU farnostem povolila zůstat. Průzkum Rating Group (zveřejněn 3. 6. 2026):
  25. 12. slaví 51 %, **jen 7. 1. 18 %, obojí 21 %**, neslaví 9 %
  (https://ua.news/en/ukraine/bilshist-ukrayintsiv-pereishli-na-sviatkuvannia-rizdva-25-grudnia-opituvannia).
  Tedy ~39 % slaví (i) 7. 1. — „many“ sedí. Pozn.: „Not every parish followed“
  zahrnuje farnosti UOC, které „nenásledovaly“ cizí rozhodnutí — mírně volné, ale
  přesné v tom, že na 7. 1. zůstaly i farnosti OCU s povolením.

## S61–S68 — pointa: rozdíl roste

- **„The thirteen days are not fixed.“** — ✅.
- **„In 2100, the old calendar has a leap day. The new one doesn't.“** — ✅ 2100
  není dělitelný 400; v revidovaném juliánském také ne (2100 mod 900 = 300).
- **„From then on, the gap is fourteen days.“** — ✅ od jul. 29. 2. 2100 =
  greg. 14. 3. 2100 (výpočet; ne od greg. 1. 3.). Do roku 2200, pak 15 — S66 to
  doplní.
- **„the Julian Christmas of 2100 will fall on 8 January 2101“** — ✅ výpočet
  (sobota 8. 1. 2101).
- **„A day every few centuries.“** — ❌ **střední.** Rozdíl roste o den ve **třech
  ze čtyř století**: 2100 → 14, 2200 → 15, 2300 → 16, (2400 beze změny), 2500 → 17
  (výpočet). Průměrně den za 133 let, tedy **skoro každé století**, ne „každých pár
  století“. Číslo je ve videu v pointě, kde ho divák bere doslova.
  *Oprava:* „And it keeps going. Another day almost every century.“
- **„Through January, into February, and slowly towards spring.“** — ✅ výpočet:
  juliánský 25. 12. připadá na gregoriánský leden až do roku 5200, **na únor
  poprvé 5300 (= greg. 1. 2. 5301)**, **na březen 9000 (= 1. 3. 9001)**,
  na 20. 3. (astronomické jaro) kolem roku 11500. „Slowly“ je namístě (tisíce let);
  „towards spring“ je směr, ne tvrzení, že se tam dostane brzy.
- **„The churches that kept the old calendar did it so that nothing would
  change.“** — ⚠️ **nízká (zjednodušení motivu).** Důvody byly věrnost tradici
  a liturgické jednotě, odmítnutí papežské autority (S31) a zachování paschálie;
  „aby se nic neměnilo“ shrnuje první a nesporně i výsledek, který chtěli. Jako
  rétorická pointa fér, jen trochu přisuzuje úmysl.
  *Oprava (volitelná):* „The churches that kept the old calendar did it to keep
  things as they were.“
- **„And they are exactly the ones whose Christmas keeps moving.“** — ⚠️ **nízká.**
  Pravda vůči **Slunci a ročním obdobím** (jul. 25. 12. byl v roce 325 ~4 dny po
  slunovratu, dnes ~16 dní, za 3 000 let v únoru) i vůči občanskému kalendáři.
  Ve vlastním kalendáři je ale pořád 25. 12. — a S04–S06 divákovi právě vysvětlily,
  že „7 January isn't a different Christmas“. Pointa tak může krátce znít jako
  rozpor s úvodem; obraz posouvajícího se listu kalendáře to nejspíš vyřeší.
  *Oprava (volitelná):* „And they are exactly the ones whose Christmas keeps
  drifting through the seasons.“

## S69 — otázka do komentářů

- Bez věcného tvrzení. ✅

---

## Souhrn

**✅ 45 · ⚠️ 13 · ❌ 1** (počítáno po tvrzeních)

| scéna | problém | závažnost | navržená formulace |
|---|---|---|---|
| S66 | rozdíl roste o den skoro každé století (3 ze 4), ne „každých pár století“ | ❌ střední | „Another day almost every century.“ |
| S18 | Velikonoce nevyklouzávaly z jara, posouvaly se hlouběji do něj, od rovnodennosti | ⚠️ střední | „…was slowly drifting away from the equinox it was tied to.“ |
| S31 | „Easter rules came from Nicaea“ vrací tvrzení, které S15 záměrně zmírnila | ⚠️ nízká–střední | „and they saw the Easter rules as coming from Nicaea, a council they shared.“ |
| S05 | „Moscow counts with a different calendar“ — občansky ne, jen církev | ⚠️ nízká | „Moscow's church just counts with a different calendar.“ |
| S15 | „Easter falls…“ — tabulkový úplněk ≥ 21. 3.; pro pravoslavné dnes astronomicky neplatí | ⚠️ nízká | „And Easter was meant to fall on the Sunday after the first full moon of spring.“ |
| S19 | bula má tři složky (i epakty) | ⚠️ nízká | „…fixed the calendar in two moves.“ |
| S23 | 3 000 let proti tropickému roku; proti roku rovnodennosti ~7 700 | ⚠️ nízká | „…drifts by less than a day in three thousand years.“ |
| S27 | Rakousko/Bavorsko 1583, Uhry 1587 | ⚠️ nízká | „Most Catholic countries switched within months.“ |
| S33 | Finsko 1921 a Estonsko 1920 přešly před 1923 | ⚠️ nízká | (netřeba) „…almost the whole Orthodox world kept counting the old way.“ |
| S38 | Tichon 1923 přijal nový styl na 24 dní | ⚠️ nízká | (netřeba) |
| S44 | přesnější proti střednímu tropickému roku, ne proti roku rovnodennosti | ⚠️ nízká | (volitelně) „and, on paper, even more accurate…“ |
| S53 | Finsko je jediná výjimka, ne „hlavní“ | ⚠️ nízká | „Finland is the one exception.“ |
| S67 | motiv zjednodušený | ⚠️ nízká | (volitelně) „…did it to keep things as they were.“ |
| S68 | „Christmas keeps moving“ vůči Slunci, ne ve vlastním kalendáři (napětí se S06) | ⚠️ nízká | (volitelně) „…whose Christmas keeps drifting through the seasons.“ |

**Pravdivé, ale zavádějící:** S05 (Moskva = celé Rusko), S15 (přítomný čas
„falls“ jako dnešní pravidlo i pro pravoslavné), S18 (vyklouzávání z jara), S31
(Nikaia jako autor pravidel), S33 + S42 (1923 jako první změna), S38 („refused“
bez epizody 1923), S53 („main“ naznačuje další výjimky), S68 (napětí se S06).

**Opravy k zápisu do `notes.md` (zadání factchecku, ne scénář):** rozdíl 14 dní
platí od **jul. 29. 2. 2100 = greg. 14. 3. 2100**, ne „greg. 1. 3. 2100“
(greg. 1. 3. 2100 = jul. 16. 2. 2100, rozdíl ještě 13).
