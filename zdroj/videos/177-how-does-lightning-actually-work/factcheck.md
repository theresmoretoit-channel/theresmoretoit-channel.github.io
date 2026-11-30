# Fact check — 177 How Does Lightning Actually Work?

Kolo 1, 2026-11-29, proti **`script 0.2.md`** (67 scén). `script.md` se
podle zadání **neměnil**; navržené opravy čeká rozhodnutí uživatele.

Značení zdroje: **[P]** primární text přečtený celý nebo v relevantní
části, **[S]** sekundární zdroj (přehled, instituce, citace v jiném
textu), **[V]** výpočet z ověřených čísel. Kde primární text nešel
přečíst, je to napsané.

### Rozhodnutí uživatele ke kolu 1 (`zpetna vazba factcheck.txt`) → v0.3

Přijaty všechny navržené opravy (S02, S03, S04, S11, S17, S27, S32–S33,
S45, S47, S52, S60, S61, S64). Odchylky od mých návrhů, všechny podle
uživatele:
- **S04** bez dvojího *too weak*: *And yet the electric fields inside
  a storm seem far too weak to start an ordinary spark.*
- **S54 + nová S54b (Pasko):** ne *„Others think sparks from ice are
  enough“* — Risonův mechanismus je víc než jiskra na hrotu ledu. Znění:
  *In 2025, one team proposed that X-rays from runaway electrons could
  trigger the first discharge. Others point to streamers, faint sparks growing from ice.*
  *(2026-11-29: „streamers“ → „tiny sparks“. Divák ten pojem nikdy neslyšel —
  uživatel se při čtení cs zeptal, co to je. Streamer je raná, studená fáze
  jiskrového výboje, takže „drobná jiskra“ ho popularizačně pokrývá a navazuje
  na S46 „a tiny spark can grow“. Netvrdí, že to STAČÍ — viz S47 níž.)*
  *(v0.5: recenze namítla, že Risonův model je soustava streamerů, ne jedna
  rostoucí jiskra → termín vrácen a hned vysvětlen přístavkem „faint sparks“.)*
  Uživatel ověřil Paska přímo v JGR (DOI 10.1029/2025JD043897); autoři
  sami píšou, že mechanismus potřebuje počáteční elektrony. Model ≠
  konsenzus, ale ani vyvrácený — proto zmínit obojí. S54b je rozdělená
  kvůli délce scény (číslo s písmenem, zbytek se nepřečíslovává).
- **S60:** *For a long time, nobody had recorded its spectrum.*
- **S45:** *a raindrop stretched out by the electric field*.

---

## 1. Incorrect — chyby, které je potřeba opravit

### S45 — *„a raindrop stretched by the wind“*
Vítr (proudění kolem padající kapky) kapku **zplošťuje**, ne protahuje.
Protažené kapky s ostrými konci, ze kterých může začít výboj, vznikají
v **silném elektrickém poli** a při srážkách kapek. Hypotéza o hydrometeorech
mluví o koróně z ledových krystalů a kapalných hydrometeorů (Rison et al.
2016 [S, citace v abstraktu a arXiv 1906.01033]).
**Návrh:** *or a raindrop pulled out of shape by the field,*

### S60 — *„no scientific instrument had ever recorded one“*
Příliš absolutní. APS Physics (komentář k Cen et al.) píše, že jde
o *„what **seems to be** the first measurement of the emission spectrum of
ball lightning“* [P, physics.aps.org/articles/v7/5]. Prvenství je ve
**spektru**, ne v jakémkoli záznamu. Martin Uman v témže komentáři řadí
pozorování jako jedinečné mezi programy, které běžně snímají blesky.
**Návrh:** *For a long time, / nobody had measured / what one is made of.*
(Navazuje to rovnou na S61, kde se světlo rozkládá na barvy.)

### S61 — *„a plateau in western China“*
Qinghaiská náhorní plošina, tým z Lan-čou; APS píše *„northwest China“* [P].
**Návrh:** *researchers on a plateau in north-west China*

---

## 2. Needs qualification — v zásadě správně, ale zjednodušeně nebo příliš jistě

### S01 — 45 záblesků za sekundu ✅ s formulací *flashing*
Christian et al. 2003 (OTD): ~1,4 mld. záblesků ročně, **44 ± 5 za
sekundu, výboje v mraku i do země dohromady** [P, abstrakt; S, NASA GHRC].
Starší číslo „100 za sekundu“ je odhad z roku 1925. *Flashing* je správně,
*striking* by bylo špatně (do země jde jen menšina).

### S02–S03 — 30 000 °C, pětkrát víc než Slunce, *„a few millionths“*
- Teplota je **špička** zpětného výboje odvozená ze spektra, ne teplota
  „vzduchu v každém blesku“. NWS: kolem 50 000 °F (≈ 27 800 °C), *„five
  times hotter than the surface of the sun“* [S, weather.gov]; Britannica
  ~30 000 °C [S]; NSSL rozpětí 18 000–60 000 °F [S]; NAP podle Orvilla 1968
  ~24 000 K [S]. Pětinásobek [V]: 27 800 / 5 500 ≈ 5,1. ✅
- Doba ohřevu: zdroje uvádějí desítky mikrosekund (arXiv 1007.3348: ~30 µs
  [S]); *„a few millionths“* je spíš horní hranice optimismu.
- *„only a few centimetres wide“* — v přečtených zdrojích jsem šířku kanálu
  **nenašel**. Běžně uváděné jsou centimetry, ale neověřil jsem to.
**Návrh:** S02 *the air inside it **can reach** about thirty thousand
degrees.* — S03 *And it gets there / **in millionths of a second.***

### S04 + S17 — *„by everything we can measure… shouldn't be able to start“*
Tohle je jádro videa a uživatel na něj upozornil právem. Rozbor:

| | hodnota | zdroj |
|---|---|---|
| konvenční průraz vzduchu, hladina moře | **2 až 3 MV/m** (Gurevič & Zybin uvádějí ≈ 2, učebnice obvykle ≈ 3) | [P] Physics Today 2005; [S] |
| závislost na výšce | úměrný hustotě vzduchu | [P] Physics Today |
| v ~5–6 km (hustota 0,54–0,60) | ≈ 1,2–1,8 MV/m | [V] |
| typická maxima naměřená v mracích (balony) | **1–2 × 10⁵ V/m**, nejvyšší ~4 × 10⁵ | [S] Space Sci. Rev. přehled; [P] Physics Today obr. 3 |
| práh **ubíhajícího průrazu** | **desetina** konvenčního, ≈ 200 kV/m u hladiny | [P] Physics Today |
| vztah naměřených maxim k tomuto prahu | maxima „generally fall within the critical-field envelope“, výjimečně až ~2× | [P] Physics Today |

Tedy: naměřená pole **jsou několikrát, typicky asi desetkrát, slabší, než
potřebuje obyčejná jiskra** [V: 150 kV/m proti 1,5 MV/m]. Jenže **sedí
přesně na práh ubíhajících elektronů** — a to je důvod, proč existuje
hypotéza S48–S53. Věta *„by everything we can measure, lightning shouldn't
be able to start“* proto tvrdí víc, než měření dovolují: nejde o to, že by
blesk „neměl začít“, ale že **obyčejná jiskra** začít nemůže.
**Návrh S04:** *And yet, by the usual rules for making a spark, / the
fields inside a storm / are far too weak for lightning to start.*
**Návrh S17, poslední tři řádky:** *The strongest fields they find /
are several times too weak / for an ordinary spark. Often about ten times.*
S15 *„about three million volts across every metre“* nechat — je to
učebnicová hodnota pro suchý vzduch; Gurevičovy 2 MV/m jsou jiná definice
prahu. S16 *„roughly half“* ✅ [V].

### S11 — −15 °C a polarita
Neindukční nabíjení při **odrazu** krupky od krystalku za přítomnosti
podchlazené vody je standardní mechanismus [S, Saunders; Luque et al. 2020].
Ale:
- teplota, pod kterou se krupka nabíjí záporně (*reversal temperature*),
  **se posouvá s množstvím kapalné vody**; při 1 g/m³ vychází kolem −20 °C
  [S, Saunders], obvykle uváděné rozmezí −10 až −20 °C;
- laboratoře se **shodují na závislosti, ale liší v poloze té hranice**
  [S, Luque et al. 2020].
Takže „pod −15 °C záporná“ je **typický případ**, ne pravidlo.
**Návrh S11:** *Each time they bounce apart, / a little electric charge
moves. / In the coldest parts of the cloud, / below about minus fifteen
degrees, / the hail **usually** comes away negative, / and the crystal
positive.*
(Zároveň *„Every collision“* → *„Each time they bounce apart“*: náboj se
přenáší při srážce, po které se částice odrazí, ne při každé.)

### S13 — struktura náboje
Kladný vrch, záporná vrstva uprostřed ✅ [S]. Vynechaná je spodní menší
kladná oblast (klasická trojvrstvá struktura); pro video přijatelné
zjednodušení. Balonová měření struktury ✅ [S, Marshall, Stolzenburg].

### S27 — Empire State Building *„about twenty times a year“*
NWS (Tri-State): **23× ročně** v průměru [S, weather.gov/okx]; Uman 20–25
[S]; provozovatel ~25 [S]. **Návrh:** *is struck more than twenty times
a year.*
Pozor na příčinu: velkou část zásahů vysokých staveb tvoří **vzestupné
blesky, které začínají ze stavby samotné** (McEachron je na ESB objevil
ve 30. letech [S, AIEE 1941 abstrakt, Time]). Podíl pro ESB jsem nenašel,
takže věta *„That's why tall buildings get hit…“* je v pořádku jen jako
„jeden z důvodů“. **Návrh:** *That's **one reason** tall buildings / get
hit again and again.*
Pořekadlo *„never strikes the same place twice“* (dotaz uživatele
2026-11-29, jestli neplatí jen v rámci jedné bouřky): časové omezení nemá,
tvrdí to obecně („neštěstí se neopakuje“). NWS ho vede mezi mýty právě
s ESB [S, weather.gov/safety/lightning-myths]. Vyvrací ho i krátká škála:
3–5 výbojů jednoho blesku jde týmž kanálem do téhož místa (S32–S33).
Beze změny textu.

### S02 — *„degrees“* → *„degrees Celsius“* (v0.6)
Uživatel po poslechu draftu: říct, v jaké stupnici. 30 000 °C ✅ (viz
S02–S03 níž; NWS ~27 800 °C, Britannica ~30 000 °C). Překlady cs/de/es
doplněny na °C.

### S32–S33 — počet výbojů a *„the same channel / the same place“*
- Rakov & Uman: **průměrně 3 až 5 výbojů** na záporný blesk do země,
  ~80 % blesků má aspoň dva [S, citace knihy]; Florida 4,6 [S].
- Interval: geometrický průměr ~60 ms, jiná měření 52 a 58 ms [S] →
  *„a few hundredths of a second“* ✅.
- **Ne vždy týmž kanálem:** část následných výbojů si vytvoří nový bod
  dopadu (Poelman et al. 2021, NHESS [S]).
**Návrh S32:** *Fresh charge **often** drains into the same channel, /
and another stroke follows. / **Three to five**, on average, / a few
hundredths of a second apart.* — S33 *You're seeing several, / **often**
in the same place.*

### S47 — *„nobody has yet shown that ice alone is enough“*
Rison et al. 2016 (Nature Communications) tvrdí opak: z měření úzkých
bipolárních událostí usuzují, že **mnoho nebo možná všechny blesky začínají
„fast positive breakdown“**, který je *„purely dielectric“* — systém kladných
streamerů v **lokálně silném poli**, iniciovaný koronou z ledu nebo kapek
[S, abstrakt a citace]. Je to tedy **seriózní tvrzení, že obyčejný průraz
s pomocí ledu stačí**. Jak takové lokálně silné pole vznikne, ale vysvětlené
není, a v roce 2019 další studie našla začátek opačné polarity [S].
**Návrh S47:** *The trouble is, / a crystal only boosts the field / over a
tiny distance. / Whether that's enough / to grow a whole bolt / is still
argued over.*

### S52 — *„in 1994, a NASA satellite… noticed“*
Compton Gamma Ray Observatory létal od 1991; BATSE byl postaven na kosmické
gama záblesky a TGF zaznamenal **náhodou**; článek vyšel **27. 5. 1994
v Science** (Fishman et al., 264, 1313) s „aspoň tuctem událostí za poslední
dva roky“ [S, abstrakt]. Tedy 1994 je rok **zveřejnění**, ne pozorování.
**Návrh:** *Then, in 1994, scientists working with a NASA satellite, /
built to watch for bursts of gamma rays / from deep space, / reported
something odd.*

### S64 — *„That fits an old idea“*
Abrahamson & Dinniss, Nature 403, 519, **2000** — není to „stará“ myšlenka.
Autoři PRL píšou opatrně: pozorování *„may be associated with the
Abrahamson-Dinniss theory“* a *„there are reasons to believe that our
observed BL is generated by the CG lightning striking to the soil“* [P].
Je to tedy **slučitelné s hypotézou**, ne její důkaz. *„fits“* to vystihuje.
**Návrh:** *That fits **an earlier** idea.* Popis *„burns slowly“* je
zjednodušení (křemíkové nanočástice z odpařené půdy pomalu oxidují [P,
úvod PRL]); přijatelné.

---

## 3. Uncertain / disputed — kde věda nemá jednoznačnou odpověď

### S54–S55 — *„What nobody has settled…“* — **nejdůležitější nález**
Stav k listopadu 2026:
- **Pasko et al. 2025**, JGR Atmospheres 130 (DOI 10.1029/2025JD043897):
  model, v němž rentgenové záření z lavin ubíhajících elektronů uvolňuje
  fotoelektrickým jevem nové elektrony a laviny se tím zesilují. Tisková
  zpráva Penn State a ScienceDaily: *„scientists finally explain how
  lightning forms“*; Pasko: *„the first precise, quantitative explanation
  for how lightning initiates in nature“* [S].
- **Rison et al. 2016**: naopak čistě dielektrický průraz (viz S47) [S].
- Gurevič & Zybin 2005: *„we don't know what actually initiates
  lightning“*, ubíhající průraz *„could be the trigger“* [P].
- Dwyer & Uman 2014 řadí iniciaci mezi deset hlavních otevřených otázek [S].

Nezávislé přijetí Paskova modelu jsem nenašel; je to model jednoho týmu,
proti kterému stojí jiná interpretace měření. **Tvrzení *„not settled“*
tedy obstojí**, ale divák, který si dohledá *„how lightning starts“*, narazí
na titulky z roku 2025, že je to vyřešené, a video bude působit zastarale.
Proto doporučuju to zmínit, ne mlčet:

**Návrh S54:**
```
What nobody has settled
is whether that's what starts lightning,
or just something lightning does.
In 2025, one team published a model
in which those electrons do start it.
Others think sparks from ice are enough.
```
S55 pak beze změny (*„…we still can't say for certain what.“*).
Alternativa bez letopočtu: *Some researchers now think they've cracked it.
Others disagree.* (kratší, ale nejde ověřit, kdo „some“ jsou).

### S22 — *„wherever the air ahead happens to give way first“*
Mechanismus krokování (vznik „space stem / space leader“ před hrotem) je
předmět výzkumu; věta žádný mechanismus netvrdí, jen že cesta není předem
daná. ✅ jako zjednodušení.

### S44 / S48 — „dvě hlavní myšlenky“
Rozdělení na „led“ a „kosmické záření“ je zjednodušení; Dwyer & Uman
počítají s tím, že mechanismus může kombinovat víc jevů [S]. S54 to
pokrývá (*It may take both…* nebo navržené znění).

### S66 — jeden jev, nebo víc
Přímo v PRL: *„There may be more than one type of BL and more than one
mechanism… Our observation is only one event that may not be
representative of all ball lightning.“* [P] ✅

---

## 4. Verified

| scéna | tvrzení | ověření |
|---|---|---|
| S07 | stoupavý proud > 100 km/h v silné bouřce | silné bouřky 30–50 m/s = 108–180 km/h [S, V] |
| S08 | kapky kapalné i při −20 °C | podchlazená voda je v bouřce běžná, nabíjecí zóna 0 až −40 °C [S] |
| S09–S10 | namrzání kapek na krupku, krystalky nahoru | standardní popis [S] |
| S15 | ~3 MV/m | učebnicová hodnota suchého vzduchu; viz výhrada u S04 |
| S16 | ve výšce zhruba polovina | práh úměrný hustotě [P]; 5–6 km = 0,54–0,60 [V] |
| S21 | krok ~50 m, pauza zlomek milisekundy | 3–200 m, typicky 50 m; intervaly 5–100 µs, typicky desítky µs [S] |
| S23 | větvení | [S] |
| S24 | sestup za několik setin sekundy | rychlost vůdčího výboje ~2 × 10⁵ m/s [S]; 5 km → 25 ms [V] |
| S26 | protivýboje ze stromů, střech, lidí | NWS uvádí „streamers“ jako jeden ze způsobů zranění [S, weather.gov/safety/lightning-struck] |
| S29 | typicky ~30 kA | medián vrcholového proudu ~30 kA z přímých měření (Berger) [S] |
| S30–S31 | zpětný výboj jde nahoru, ~třetina c | Idone & Orville 1982: průměr u země 1,1 × 10⁸ m/s (0,37 c), první výboje 9,6 × 10⁷ (0,32 c); výš pomalejší [S, abstrakt] |
| S34–S36 | ohřev rychlejší než expanze, tlak mnohonásobně vyšší, výbuch = hrom | přetlak ~10 bar, rázová vlna, do ~10 m z ní je zvuk [S] |
| S38–S40 | dunění z délky kanálu, blízko prásk | NWS: zvuk z různých částí kanálu dorazí v různý čas [S] |
| S39 | klikatý kanál → *„uneven bursts that pile up“* | Ribner & Roy 1982 (JASA 72(6)): příspěvky úseků se většinou vyruší, kromě úseků **kolmých k paprsku zvuku** — ty dají soustředěné prásknutí; tento „corner effect“ vysvětluje desítky sekund dunění. Few 1974: 80 % energie krátkého úseku do ±30° od roviny kolmé na úsek [S, NAP kap. 31, abstrakt]. Nárazy tedy nedělají OHYBY, nýbrž úseky natočené k posluchači — znění *bursts* je správně, *„každý ohyb prásk“* by nebylo. (2026-11-29: zamítnut návrh recenze nahradit to *„reaches you at different times“* — to říká už S38.) |
| S41 | 3 s na kilometr | NWS [S]; 343 m/s → 2,9 s/km [V] |
| S42 | slyšet do ~15 km, lom zvuku nahoru | NOAA 10 mil (16 km), HKO 15 km; teplý vzduch u země ohne zvuk vzhůru [S] |
| S49 | sekundární elektrony z kosmického záření | Gurevič & Zybin: *„stimulated by cosmic-ray secondary electrons“* [P] |
| S50–S51 | lavina, téměř rychlost světla, desetkrát slabší pole | [P] Physics Today |
| S52–S53 | BATSE, gama záblesky z bouřek, ubíhající elektrony | Fishman et al. 1994 [S]; Physics Today [P] |
| S57 | Roger Jennison, radioastronom | Jodrell Bank, později Univ. of Kent [S, Wikipedia] |
| S57–S58 | let, záblesk, koule | přepis dopisu [S, pupman.com]; shodný citát v Science Focus [S]: *„Eastern Airlines Flight EA 539 on a late night flight from New York to Washington“*, *„0005 h EST, March 19, 1963“*, *„enveloped in a sudden bright and loud electrical discharge“*, *„Some seconds after this a glowing sphere a little more than 20 cm in diameter emerged from the pilot's cabin“*, ~50 cm od něj, *„maintaining the same height and course“*, *„straight down the whole central aisle“* |
| S59 | Nature 1969 | Nature 224, 895 (1969), dopis *Ball Lightning* [S, nature.com záznam] |
| S59 | koule plují, mizí po několika sekundách | PRL úvod: průměr 1–100 cm, vodorovně několik m/s, život 1–10 s [P] |
| S61 | 2012, štěrbinové spektrografy, natáčeli obyčejné blesky | *„In the summer of 2012, at Qinghai… experiment on spectrum of natural CG lightning with two slitless spectrographs, the BL occurred accidentally“*; 23. 7. 2012 [P] |
| S62 | z místa úderu, ~1,5 s, posun po zemi | *„generated by a cloud-to-ground lightning strike“*; *„luminous duration of 1.64 s“*; vodorovně ~8,6 m/s, ~10 m, vystoupala ~3 m; vzdálenost 0,9 km [P] |
| S63 | křemík, železo, vápník = půda | *„strong emission lines from silicon, iron, and calcium… the main components of soil“* [P] |
| S65 | v letadle nebyla půda | logický závěr; Jennison: *„all-metal airliner“* [S] |

**Jennisonův dopis jsem v originále nečetl** — Nature je za přihlášením.
Detaily jsou z přepisu dopisu v e-mailové konferenci (2002) a z citátu
v Science Focus, které se shodují. Scénář nic navíc netvrdí: neříká, že
do letadla uhodil blesk (Jennison píše jen o výboji, který letadlo
„obklopil“; Wikipedie to přehání na *lightning strike*).

**Dohledáno po kole 1** (všechno [S], ponecháno beze změny textu):
- S02 *„only a few centimetres wide“* — Britannica: vodivé jádro 1–2 cm,
  po vyrovnání tlaku *„a few centimetres“*; NSSL: *„one to two inches“*
  (2,5–5 cm). ✅
- S07 *„often more than ten kilometres tall“* — vrcholky bouřkových mraků
  obvykle 12–18 km (40–60 tis. stop), strop dává tropopauza 10–15 km
  (Britannica). *Often* je na místě. ✅
- S59 *„described it for centuries“* — Widecombe-in-the-Moor 21. 10. 1638,
  dobové pamflety: *„a great fiery ball come in at the window“* (Met Office
  archiv, Wikipedie); Durhamská univerzita našla ještě starší popis od
  Gervasia z Canterbury (12. stol.). ✅ sekundárně.

**Dohledáno při kreslení diagramů (2026-11-29):**
- S45–S47 statická permitivita ledu 92 (0 °C) až 103 (−45 °C), dielektrická
  relaxace ~10⁻⁴ s [S, Evans, *Dielectric properties of ice and snow — a review*,
  J. Glaciology 5(42), 1965]. Pole v mraku se mění za sekundy → platí statická
  hodnota; diagram bere ε = 95. Zesílení na hrotu jehlice 10:1 vychází 32,7×
  (vodič 49×) [V, depolarizační faktor protáhlého sféroidu].
- S63 polohy čar jen orientačně: Si I 390,5, Ca I 422,7, Fe I 438,3 nm
  (po jedné výrazné čáře prvku; Cen et al., PRL 112, 035001, 2014) [S, z paměti
  — v obraze bez čísel, tvrdí se jen pořadí].

---

## 5. Sources

Primární a odborné:
- Christian, H. J. et al. (2003), *Global frequency and distribution of
  lightning as observed from space by the Optical Transient Detector*,
  JGR 108(D1) — https://ghrc.nsstc.nasa.gov/pub/doc/preservation/lis/documents/otd/instrument_description/GlobalFreqDistLightningObsfromSpacebyOTD.pdf
- Gurevich, A. V., Zybin, K. P. (2005), *Runaway breakdown and the
  mysteries of lightning*, Physics Today 58(5) —
  https://physicstoday.aip.org/features/runaway-breakdown-and-the-mysteries-of-lightning
- Dwyer, J. R., Uman, M. A. (2014), *The physics of lightning*, Physics
  Reports 534 — https://ui.adsabs.harvard.edu/abs/2014PhR...534..147D/abstract
  (jen abstrakt a citace)
- Rison, W. et al. (2016), *Observations of narrow bipolar events reveal
  how lightning is initiated in thunderstorms*, Nature Communications 7,
  10721 — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4756383/
- Pasko, V. P. et al. (2025), *Photoelectric Effect in Air Explains
  Lightning Initiation and Terrestrial Gamma Ray Flashes*, JGR Atmospheres
  130 — https://pure.psu.edu/en/publications/photoelectric-effect-in-air-explains-lightning-initiation-and-ter/ ;
  tisková zpráva https://www.psu.edu/news/engineering/story/bolt-born-atmospheric-events-underpinning-lightning-strikes-explained
- Fishman, G. J. et al. (1994), *Discovery of Intense Gamma-Ray Flashes of
  Atmospheric Origin*, Science 264, 1313 —
  https://scilit.com/publications/53b2753090f1e7a91aa267cf8af79146
- Idone, V. P., Orville, R. E. (1982), return stroke velocities —
  https://earthref.org/ERR/45830
- Luque, M. Y. et al. (2020), laboratorní nabíjení krupek —
  https://csdms.colorado.edu/w/images/Luque2020.pdf
- Saunders, C. P. R., preprint ICAE 2014 —
  https://www.nssl.noaa.gov/users/mansell/icae2014/preprints/Saunders_245.pdf
- Poelman, D. R. et al. (2021), NHESS 21, 1909 —
  https://nhess.copernicus.org/articles/21/1909/2021/nhess-21-1909-2021.html
- Cen, J., Yuan, P., Xue, S. (2014), *Observation of the Optical and
  Spectral Characteristics of Ball Lightning*, PRL 112, 035001 —
  https://link.aps.org/doi/10.1103/PhysRevLett.112.035001 (přečteno celé
  z kopie https://fisherp.mit.edu/wp-content/uploads/2020/04/PhysRevLett.112.035001.pdf)
- Ball, P. (2014), *First Spectrum of Ball Lightning*, Physics 7, 5 —
  https://physics.aps.org/articles/v7/5
- Abrahamson, J., Dinniss, J. (2000), Nature 403, 519 (citováno v PRL)
- Jennison, R. C. (1969), *Ball Lightning*, Nature 224, 895 —
  https://www.nature.com/articles/224895a0 (za přihlášením); přepis
  https://pupman.com/listarchives/2002/September/msg00644.html ; citát
  https://www.sciencefocus.com/space/the-ufos-that-scientists-think-are-real-but-cant-explain

Instituce:
- NWS, teplota blesku — https://www.weather.gov/safety/lightning-temperature
- NWS, jak blesk zasáhne člověka (streamery) — https://www.weather.gov/safety/lightning-struck
- NWS Tri-State, Empire State Building 23× ročně — https://www.weather.gov/okx/LightningSafetyAwarenessWeek
- NOAA JetStream, zvuk hromu a lom — https://noaa.dev.woc.noaa.gov/jetstream/lightning/sound-of-thunder
- Hong Kong Observatory, dosah hromu — https://www.hko.gov.hk/en/education/weather/meteorology-basics/00020-why-we-cannot-hear-the-thunder-of-a-distant-lightning.html
- NSSL Severe Weather 101 — https://www.nssl.noaa.gov/education/svrwx101/lightning/faq
