# Fact check — 189 Why Is Most of the World's Steel Still Made the 1952 Way? (scénář 0.2)

Prověřeno 2026-12-05. Primární zdroj čísel je **worldsteel, *World Steel in
Figures*** 2021–2026 (dál WSIF; PDF staženy a čteny přes `pdftotext`),
https://worldsteel.org/wp-content/uploads/World-Steel-in-Figures-2026.pdf .
Technika konvertoru hlavně z **Holappa (2019)**, *Historical overview on the
development of converter steelmaking*, Min. Proc. Extr. Metall.,
doi:10.1080/25726641.2018.1539538 (dál [H],
https://acris.aalto.fi/ws/portalfiles/portal/39373625/CHEM_Holappa_2019_the_development_of_converter_steelmaking_MinProExtMetal.pdf),
**Haile & Holappa (1995)**, *Current status of converter steelmaking*, OSTI
374102 (dál [HH], https://www.osti.gov/etdeweb/servlets/purl/374102) a **US EPA
AP-42 §12.5** (dál [EPA], https://www.epa.gov/sites/default/files/2020-11/documents/c12s05.pdf).
Položky *počítáno* jsou odvozené, ne opsané. Kde je zdroj jen z výtahu
vyhledávače (stránka neotevřena), je to u položky napsané.

> **Zapracováno ve scénáři 0.3 (2026-12-05):** všech 10 oprav (❌ i ⚠️) v navrženém
> znění, z volitelných S32 *about a fifth*, S43, S49 *about a third*, S61.
> Nadpisy níž citují znění 0.2.

---

## Shrnutí: co ve scénáři změnit

**Neprošlo (❌) — nutno opravit:**

| scéna | problém | navržené znění |
|---|---|---|
| **S05** | tranzistor je z **prosince 1947** a první proudové dopravní letadlo (Comet) létalo s cestujícími od **2. 5. 1952** — obojí je starší než listopad 1952, takže „since then“ neplatí | `Since then we've had jumbo jets,` / `the microchip, the internet.` (Boeing 747 1970, integrovaný obvod 1958, ARPANET 1969) |
| **S26** | „by 1970 … half“ je jen z Wikipedie; technická literatura uvádí **40 % v roce 1970** (a ~60 % až kolem 1990), odhad po zemích dává taky ~40 % | `By 1970, it made two tonnes` / `of every five in the world.` |
| **S63** | podíl BOF **neklesá čtyři roky, ale tři**: 2020 73,2 → 2021 70,8 → **2022 71,5** → 2023 71,1 → 2024 70,4 → 2025 69,4 % | `has slipped three years in a row.` (zbytek scény beze změny) |

**Upravit (⚠️) — tvrzení je nepřesné nebo přestřelené:**

| scéna | problém | navržené znění |
|---|---|---|
| **S08** | tavba v otevřené peci trvala **8–12 h** (Wikipedia 8–8,5 h jen příprava, Primetals 10–12 h); „the better part of a working day“ je méně než pracovní den | `A single batch took` / `eight hours or more.` |
| **S09** | doba celého cyklu (tap-to-tap) je **25–45 min** [EPA], ale indická učebnice NPTEL uvádí 50–60 min; „well under“ je na hraně | `does the job in under an hour.` |
| **S29** | plamen v hrdle platí jen u otevřených digestoří; moderní závody (i Linec) spalování v hrdle potlačují a CO jímají jako palivo | `The carbon burns to carbon monoxide,` / `a gas that roars out of the vessel.` / `Modern plants catch it as fuel.` / `The silicon burns too.` |
| **S31** | šrot JE surovina (15–25 % kovové vsázky, cca pětina oceli) — „not mainly as raw material“ přestřeluje; chladivo je jeho druhá role, ne hlavní | `It's not just raw material.` / `It's a coolant.` |
| **S36** | moderní elektropec bere **30–40 % energie chemicky** (plynové hořáky, vhánění uhlíku a kyslíku), takže „doesn't burn anything“ neplatí | `It runs mainly on electricity.` (místo `It doesn't burn anything.`) |
| **S54** | „you can't replace one half on its own“ — thyssenkrupp v Duisburgu nahrazuje vysokou pec přímou redukcí + **elektrickými tavicími agregáty, které dál krmí stávající konvertory**. Jde to, jen je to obtížné a drahé | `And it's hard to replace one half` / `on its own.` |
| **S65** | průměrná životnost oceli v užívání je **~40 let** (worldsteel), budovy až 100 let; dnešní ocel je tedy v průměru šrot 2060. let, „2070s“ platí jen pro budovy | `is the scrap of the 2060s and beyond.` |

**Volitelná zpřesnění (✅, ale šlo by líp):**

- **S43** — metrika je přesně „podíl elektroocele na výrobě surové oceli“; pro
  jistotu: `fifteen percent of its steel` / `from electric furnaces by 2025.`
- **S61** — elektropec v Linci **nahrazuje vysokou pec č. 5** (není to přidaná
  kapacita); kdo chce, může doplnit: `in place of one of its blast furnaces.`
- **S49** — číslo jde říct: IEA — šrot dnes tvoří **asi třetinu (32 %)**
  kovové vsázky celého odvětví, do 2050 i v ambiciózním scénáři **45 %**:
  `Today, old steel supplies about a third` / `of what goes into new steel.` /
  `Even by 2050, it should be under half.`
- **S32** — číslo podílu šrotu ve vsázce jde říct jako **„about a fifth“**
  (Holappa: *typically 15–25 %*; náš výpočet tepelné bilance ~17 %; worldsteel
  *up to 30 %*). Čtvrtinu bych neříkal, 25–30 % z Wikipedie je bez citace.

**Počty (66 scén, 92 tvrzení = nadpisů níž):** ✅ **82** prošlo,
⚠️ **7** upravit, ❌ **3** neprošlo.

---

## 1. Háček a dnešní čísla

### S01 — „Every second, the world makes nearly sixty tonnes of steel.“
WSIF 2026, *Major steel-producing countries*: svět **1 848,9 Mt** (2025).
*Počítáno:* 1 848,9·10⁶ t / 31 557 600 s = **58,6 t/s**. ✅

### S01 — „Bridges, ships, cars, rails, the frame of the building…“
Výčet užití, bez kvantifikace. ✅

### S02 — „About forty of those tonnes come out of one kind of vessel.“
WSIF 2026, *Crude steel production by process, 2025*: oxygen **69,4 %**.
*Počítáno:* 1 848,9 × 0,694 = 1 283 Mt → **40,7 t/s**. ✅

### S02 — „A giant pot that tilts, with a pipe lowered into it from above.“
[HH] s. 17: *„The LD vessel is tilted by about 30–40°… An oxygen lance is
gradually lowered up to a specified distance from the liquid metal surface.“* ✅

### S03 — „pure oxygen, faster than the speed of sound“
Platí obecně, ne jen u Lince. [HH] s. 9: *„The exit velocity of oxygen is
about 1.5 to 2.5 times the velocity of sound.“* [H]: *„oxygen top blowing via
a water-cooled supersonic lance“*; Liu et al., ISIJ Int. 64(8) 2024: tryska
navržena na Mach 1,98
(https://www.jstage.jst.go.jp/article/isijinternational/64/8/64_ISIJINT-2023-169/_html/-char/en).
Lavalovy trysky jsou standard. ✅

### S03 — „No fuel goes in. None at all. The metal heats itself.“
[EPA]: *„The reactions are exothermic, i. e., no external heat source is
necessary.“* voestalpine 2012 i Wikipedia (autogenní proces). Teplo přináší
i horké surové železo, ale palivo se nepřidává. ✅

### S04 — „That design took its modern form in 1952, in Linz, in Austria.“
voestalpine (tisková zpráva 27. 11. 2012): *„on 27 November 1952, the
world's first LD steelmaking plant was commissioned“*
(https://voestalpine.com/group/en/media/press-releases/2012-11-27-voestalpine-celebrates-60-years-of-the-ld-process). ✅

### S05 — „Since then we've had jet airliners, the transistor, the internet.“
**Tranzistor:** Bardeen a Brattain, Bell Labs, **16. 12. 1947**
(https://www.computerhistory.org/siliconengine/invention-of-the-point-contact-transistor/).
**Proudové dopravní letadlo:** de Havilland Comet, první let 1949, pravidelná
linka BOAC **2. 5. 1952** (https://en.wikipedia.org/wiki/De_Havilland_Comet).
Obojí je **před** listopadem 1952. Internet (ARPANET 1969) sedí. ❌ →
`Since then we've had jumbo jets, / the microchip, the internet.`
(Boeing 747 v provozu 1970; integrovaný obvod Kilby 1958.)

### S05 — „most of the world's steel is still made the 1952 way“
69,4 % (WSIF 2026). ✅

### S06–S07 — řečnické otázky
Bez tvrzení. ✅

## 2. Otevřená pec a rychlost konvertoru

### S08 — „In 1952, most steel came from open-hearth furnaces“
Celosvětová řada podle procesů pro 1952 nenalezena; skládá se z dílčích dat:
USA 1952 **89 %** OH (USBM Minerals Yearbook 1953, výtah,
https://search.library.wisc.edu/digital/A3JJQ2MCFDKTP28Z/text/A7IYYCYJZ6IIBO8G),
Británie a USA do 1950 **90 %** (Britannica, výtah,
https://www.britannica.com/technology/steel/Bessemer-steel), UNIDO: otevřená
pec dělala **70 % světové oceli v roce 1955** a 40 % v roce 1970 (výtah,
https://downloads.unido.org/ot/48/05/4805202/20001-_20591.pdf). Kontinentální
Evropa (Francie, Belgie, Lucembursko, část Německa) dělala hodně v Thomasových
konvertorech, ale USA samy daly ~40 % světové výroby. ✅

### S08 — „heated by burning gas“
Wikipedia: *„The furnace is heated using burning gas“*; jezdilo se i na olej
(https://en.wikipedia.org/wiki/Open-hearth_furnace). ✅

### S08 — „A single batch took the better part of a working day.“
Wikipedia: *„Preparing a heat usually takes eight to eight and a half hours,
and longer to finish the conversion into steel.“* Primetals: *„10–12 hours …
using Siemens-Martin furnaces“*
(https://www.primetals.com/en/metals-magazine/the-history-of-ld-steelmaking-back-to-the-roots/).
Time 1962: 8 h. „Better part of a working day“ = méně než 8 h, tedy
**podhodnoceno**. ⚠️ → `A single batch took / eight hours or more.`

### S09 — „does the job in well under an hour“
Celý cyklus: [EPA] *„full furnace cycle typically ranges from 25 to 45
minutes“*; Primetals *„less than 40 minutes“*; NPTEL (IIT, kurz 113104059,
přednáška 13) *„tap to tap time varies in between 50 to 60 minutes“*.
⚠️ → `does the job in under an hour.`

### S09 — „The blowing itself takes about twenty minutes“
[HH] s. 17: *„Total blowing time may vary from 17 to 22 minutes.“* NPTEL:
15–20 min. ✅

### S09 — „today a single vessel can hold three hundred tonnes“
Primetals: *„Average LD converter heat sizes are around 180 tons“*, 330 t
*„one of the world's largest“*, 300t konvertory do Španělska a Polska;
thyssenkrupp Duisburg 400 t (AIST,
https://aist.org/thyssenkrupp-steel-europe-commissions-new-sms-siemag-converter).
„Can hold“ platí; průměr je ~180 t. ✅

### S10 — „That's why it took over the world.“
Rétorika; podložena S26. ✅

## 3. Elektropec a USA (úvod)

### S11 — „another way to make steel, a cleaner one“
worldsteel (data 2024, WSIF 2026 s. 6): **šrot-EAF 0,69 t CO₂/t** proti
**BF-BOF 2,34**. Metodika zahrnuje Scope 1 a 2 (tj. **i emise z elektřiny ze
sítě**) a část Scope 3
(https://worldsteel.org/wider-sustainability/sustainability-indicators/sustainability-indicators-report-2025/).
Závislost na síti je skutečná (Columbia CGEP: elektřina dává 0,42 t CO₂/t na
americké síti, 0,65 t/t na čínské,
https://www.energypolicy.columbia.edu/publications/low-carbon-production-iron-steel-technology-options-economic-assessment-and-policy/),
ale i na uhelné síti zůstává šrot-EAF zhruba na třetině BF-BOF. ✅

### S11 — „and it's more than a century old“
Héroult, první průmyslová oblouková pec na ocel, **La Praz, 9. 10. 1900**
(Techniques de l'Ingénieur M7700,
https://www.techniques-ingenieur.fr/en/resources/article/ti554/electric-steelworks-m7700/history-of-the-arc-furnace-1). ✅

### S11 — „In America, it has already won.“
WSIF 2026: USA electric **71,3 %** (odhad „e“). ✅

### S12 — přechodová věta
✅

## 4. Ocel, uhlík, Bessemer

### S13 — „Steel is iron with just a little carbon … usually well under one percent“
worldsteel definice: ocel má méně než 2 % C. Běžné třídy: [H] konec foukání
*„between 1 and 0.02wt%C“*, [HH] typicky 0,04–0,06 %. „Usually well under
one percent“ ✅

### S14 — „about four percent, plus silicon … hard, but brittle“
[H]: *„hot metal carbon, usually between 4 to 4.5wt%“*; Wikipedia: 0,2–0,8 %
Si. Křehkost litiny: Föll, Univ. Kiel
(https://www.tf.uni-kiel.de/matwis/amat/iss/kap_9/backbone/r9_5_1.html):
*„But the stuff is brittle“*. ✅

### S15 — „making steel is mostly about getting carbon out … burn it, with oxygen“
Zjednodušení (odchází i Si, Mn, P), ale oxidační rafinace je podstata. ✅

### S16 — „In 1856, Henry Bessemer … blowing air through molten iron“
Patent a přednáška v Cheltenhamu 1856 (Wikipedia „Bessemer process“). ✅

### S16 — „It worked spectacularly. A batch took about twenty minutes.“
[H]: *„silicon and carbon were oxidized and removed from molten iron in
10-20 minutes“*. „About twenty“ je horní hranice, přijatelné. ✅

### S17 — „air is mostly nitrogen … some of it ended up in the steel, making it brittle“
Vzduch 78 % N₂. [H]: *„considerable dissolution, up to 150-200 ppm [N] …
harmful effects on steel quality“*; patent US3184344A (Hoesch): *„One of the
main causes of age deterioration of steel is the presence of nitrogen“*
(https://patents.google.com/patent/US3184344A/en). Křehnutí stárnutím. ✅

### S18 — „for the next hundred years, much of the world's steel came from the slow open hearth“
Martin 1865, dominance do 60. let (Britannica: *„for most of the 20th century
accounted for the major part of all steel made in the world“*, výtah). ✅

### S19 — „Everyone knew the fix: use pure oxygen. Bessemer himself had patented the idea.“
Wikipedia „Basic oxygen steelmaking“: Bessemer *„had patented a steelmaking
process involving oxygen blowing“* (UK patent č. 2207, 1856). Jen sekundární
zdroj; Asianometry totéž. Primární patent nečten. ✅ (S)

### S19 — „pure oxygen was far too expensive to use by the tonne“
Wikipedia: *„For nearly 100 years commercial quantities of oxygen were not
available or were too expensive.“* Primetals: kyslík *„had become far cheaper
to produce than in the days of Henry Bessemer“*. ✅

### S20 — „That changed between the wars, when new machines made oxygen cheap by liquefying air.“
Linde-Fränklův regenerátorový proces: Fränklův patent 1928, Linde ho
v časové ose vede pod **1934** (https://www.vhkk.org/page/biografien/pdf/Geschichte_der_Luftzerlegung.pdf);
73 zařízení postaveno 1930–1941 a 98% kyslík za 1,5 Pf/m³ v roce 1936
(abstrakt USBM, výtah). [H]: *„In the 1920 - 30s large scale production of
oxygen gas was established“*. Rok scénář neuvádí, „between the wars“ sedí.
Skutečně levný (tonážní) kyslík pro ocelárny přišel až po válce, ale
„made oxygen cheap“ v meziválečném smyslu obstojí. ✅

### S21 — „Blown in from below, pure oxygen … burned through the nozzles and the lining.“
[H]: *„numerous attempts were made to use oxygen; however, catastrophic wear
of the bottom or tuyere area was stated to occur“*; obohacení vzduchu jen na
30–35 % O₂ *„due to the wear of nozzles and the bottom“*. [HH]: top blowing
*„avoided the problem of local hot spot and lining wear characteristic for
bottom blowing“*. Spodní foukání se později vyřešilo obalovými tryskami
s uhlovodíky (OBM 1967, Q-BOP). ✅

### S22 — „blow from above. A water-cooled lance, its tip held over the molten metal, never touching it.“
NPTEL: *„pure oxygen is blown from top through a water cooled lance“*; výška
trysky nad lázní 1,3–1,7 m (Liu 2024), na začátku foukání až 2–4 m. ✅

## 5. Durrer, Linec, LD

### S23 — „In 1948, in Switzerland, Robert Durrer showed that it could work.“
[HH] s. 7: *„In 1948 Dürrer with Dr. Hellbrügge made experiments with top
blowing at von Roll in Gerlafingen in 2.7 t pilot which seemed very
successful.“* Wikipedia: první ocel 1. nebo 3. 4. 1948. ✅

### S23 — „Two state steelworks in Austria, in Linz and in Donawitz, made it work at industrial scale.“
VÖEST znárodněn v červenci 1946 (Wikipedia „Voestalpine“); Wikipedia „Robert
Durrer“: VÖEST a ÖAMG *„two Austrian state-owned companies“*. ✅

### S24 — „war-damaged industry to rebuild, and very little scrap“
Primetals: *„Metallic scrap, however, was scarce“*; Linec měl dvě otevřené
pece a čtyři elektropece, *„scrap-intensive production processes“*.
Wikipedia „Voestalpine“: *„the Allied bombers levelled most of Linz, too“*;
VÖEST hlavní příjemce Marshallova plánu. ✅

### S25 — „On the twenty-seventh of November 1952, the first converter in Linz made its first steel.“
voestalpine Stahl: *„the first 30 tons of LD steel were tapped from the
converter on 27 November 1952“*
(https://www.voestalpine.com/stahl/en/Stories/60-years-of-the-Linz-Donawitz-LD-process).
Primetals uvádí spuštění 26. 11. 1952 (patrně zapálení, ne odpich);
**oficiální otevření 5. 1. 1953** (Austria-Forum, výtah,
https://austria-forum.org/af/AEIOU/LD-Verfahren) — odtud „leden 1953“
u Asianometry. „Made its first steel“ = odpich 27. 11. ✅

### S25 — „LD, for Linz-Donawitz“
Primetals: *„“LD” is derived from Linz and Donawitz“*; Donawitz od 22. 5. 1953. ✅

### S26 — „Elsewhere, it's usually called basic oxygen steelmaking.“
✅ (BOS/BOF/BOP; [HH]: *„also is called the basic oxygen process“*).

### S26 — „By 1970, it made half of all the steel in the world.“
Jen Wikipedia: *„By 1970, half of the world's … steel output was produced in
oxygen converters“* (bez dohledatelného čísla). Proti tomu [HH] s. 26:
*„contributed less than 5 % to world production in 1960, the share went up
to 40 % in 1970 and in 1992 it went up to 60 %“*; UNIDO: otevřená pec v 1970
ještě 40 %. Asianometry: „over half by 1974“.
*Počítáno* po zemích (1970, svět 595 Mt): Japonsko 93 Mt × ~79 %, USA 119 Mt
× 48 % (USBM: BOP přes 50 % až ve 2. pololetí 1970), SSSR 116 Mt × ~17 %,
ES ~110 Mt × ~45 %, UK 28 Mt × ~33 %, ostatní malé → **~235–240 Mt ≈ 40 %**.
❌ → `By 1970, it made two tonnes / of every five in the world.`

## 6. Uvnitř konvertoru

### S27 — „Molten iron arrives … at well over a thousand degrees.“
NPTEL: surové železo *„from around 1250°C to 1300°C“*; [HH] obr.:
1300/1350 → 1650/1700 °C. ✅

### S28 — naklopení, nalití, vzpřímení, tryska dolů, kyslík
[HH] s. 17 popisuje přesně tento sled. ✅

### S29 — „The carbon burns to carbon monoxide, which roars out … as a flame.“
CO: [HH] *„waste gases contain approximately 90 % CO and 10 % CO2“*.
Plamen: [EPA] CO *„can be controlled by combustion at the mouth of the
furnace … as with open hoods, or combustion can be suppressed at the furnace
mouth, as with closed hoods“*; u uzavřených se *„CO is flared at the scrubber
outlet stack“*. Moderní závody (i voestalpine) plyn jímají jako palivo
(LD plyn). ⚠️ → `The carbon burns to carbon monoxide, / a gas that roars out
of the vessel. / Modern plants catch it as fuel. / The silicon burns too.`
(Pozor i na obraz: plamen nad hrdlem odpovídá staršímu provozu.)

### S29 — „The silicon burns too.“
[H]: křemík *„is oxidized via strongly exothermic reaction“*; steeluniversity:
*„Phosphorus and silicon oxidation is highly exothermic“*. ✅

### S30 — „the metal gets hotter as it goes, to around sixteen hundred and fifty degrees, with no fuel at all“
voestalpine 2012: *„tapped into a ladle at a temperature of roughly 1650 °C“*;
[H] cíl 1 650–1 700 °C. ✅

### S31 — „it makes too much heat. So before the iron goes in, the crew tips in a load of scrap“
[H]: přebytek tepla *„must be compensated by cooling with recycled steel
(scrap), the amount being typically 15-25% of the total charge weight“*.
[EPA]: *„A typical BOF cycle consists of the scrap charge, hot metal charge,
oxygen blow…“*; [HH]: *„Hot metal is then poured on the scrap.“* ✅

### S31 — „Not mainly as raw material. As a coolant.“
voestalpine: *„a cooling agent (scrap or sponge iron)“*. Šrot ale tvoří
15–25 % kovové vsázky a tedy asi pětinu vyrobené oceli — je to plnohodnotná
surovina, jejíž *množství* určuje tepelná bilance. „Not mainly“ přestřeluje.
⚠️ → `It's not just raw material. / It's a coolant.`

### S32 — „Scrap is only part of the load. Add too much, and there isn't enough heat to melt it all.“
[H] viz výše; [HH]: s předúpravou železa *„the heat sources in the converter
have become insufficient, being required the operation of high hot metal
ratio“*. ✅
**Podíl šrotu (sporný bod):** [H] *typically 15–25 %* (jeho vzorová bilance
97 t železa + 20 t šrotu = **17 %**); [EPA] *„typically 70 percent molten
metal and 30 percent scrap“* (americká praxe, horní mez); worldsteel *„The
BF-BOF route can use up to 30% recycled steel“*
(https://worldsteel.org/about-steel/what-is-steel/); Wikipedia 25–30 % bez
citace. *Počítáno* z tepelné bilance (jen C a Si): ~17 %. Když chce scénář
číslo: **„about a fifth“**, ne „a quarter“.

### S33 — „Twenty minutes later, the carbon is gone … three hundred tonnes of steel pour out“
Foukání 17–22 min [HH]; 300 t viz S09 (velký konvertor, průměr ~180 t). „The
carbon is gone“ = sníženo na setiny procenta. ✅

### S34 — „Not fuel, not electricity. Most of what goes in has to be molten iron, fresh from a blast furnace.“
Surové železo 70–85 % vsázky ([H], [EPA]). Prakticky všechno tekuté železo
dnes pochází z vysoké pece (malý zbytek z COREX/FINEX). ✅

### S35 — rétorika
✅

## 7. Elektropec

### S36 — „It doesn't burn anything.“
Moderní EAF: ~60 % energie elektrické, ~40 % chemické (hořáky na zemní plyn,
vhánění uhlíku a kyslíku; Springer, Metall. Mater. Trans. B 2022,
https://link.springer.com/article/10.1007/s11663-022-02576-5, výtah); grafitové
elektrody se spotřebovávají. ⚠️ → `It runs mainly on electricity.`

### S36 — „melts scrap with an electric arc between giant graphite electrodes“
Standard (Wikipedia „Electric arc furnace“). Přirovnání k blesku je
metafora. ✅

### S37 — „Or new iron, made from ore without a blast furnace … Just a lot of electricity.“
DRI do EAF (Midrex; viz S57). Spotřeba 400–500 kWh/t u šrotu (výtah). ✅

## 8. Svět se dělí

### S38 — „In the United States, about seven tonnes of steel in ten now come from electric furnaces.“
WSIF 2026: **71,3 %** (odhad). ✅

### S39 — „biggest steelmakers were famously slow to adopt the converter“
McLouth Steel konec 1954, US Steel a Bethlehem až **1964** (Wikipedia „Basic
oxygen steelmaking“); klasická teze Adams & Dirlam (1966), QJE 80(2):167–189;
Oster (1982) ukazuje i racionální důvody. „Famously“ obstojí. ✅

### S39 — „has mostly moved past it“
USA BOF 28,7 % (WSIF 2026). ✅

### S40 — „It makes just over half of the world's steel, and about nine tenths of that in oxygen converters.“
WSIF 2026: Čína **960,8 Mt** (odhad) = **52,0 %** světa; oxygen **89,4 %**. ✅

### S41 — „China alone makes about two thirds of all the converter steel on Earth.“
*Počítáno:* 960,8 × 0,894 = 859,0 Mt; 859,0 / 1 283,1 = **66,9 %**. ✅

### S41 — „Leave China out, and the 1952 way is … just under half.“
*Počítáno:* (1 283,1 − 859,0) / (1 848,9 − 960,8) = 424,2 / 888,1 =
**47,8 %** (2024: ~48,2 %). ✅

### S42 — „a fact about China“
Interpretace S40–S41. ✅

### S43 — „Its target was fifteen percent electric steel by 2025.“
MIIT, NDRC a MEE, *Guiding Opinions on Promoting High-Quality Development of
the Iron and Steel Industry*, 工信部联原〔2022〕6号 (20. 1. 2022, publ.
8. 2. 2022): *„电炉钢产量占粗钢总产量比例提升至15%以上“* = **podíl
elektroocele na výrobě surové oceli na 15 % a víc**
(https://www.gov.cn/zhengce/zhengceku/2022-02/08/content_5672513.htm).
(30% „šrotový poměr“ byl jen v návrhu z prosince 2020; finální text má
300 Mt využitého šrotu.) ✅

### S43 — „It reached about eleven.“
WSIF 2026: Čína electric **10,6 %** — **táž metrika** (podíl EAF na surové
oceli), ale odhad. CREA (H2 2025): *„data suggest the EAF share remains
close to 10% through 2025“*
(https://energyandcleanair.org/wp/wp-content/uploads/2026/03/CREA_China_Steel-Industry-Decarbonisation-Biannual-Review_H2-2025.pdf). ✅

## 9. Proč nejde všechno přepnout: šrot

### S43b — „A converter can only take a little of it. An electric furnace can run almost entirely on it.“
Doplněno po draftu (2026-12-05). Konvertor: viz S32 — šrot typicky 15–25 %
vsázky [H], nejvýš ~30 % [EPA, worldsteel], omezuje to tepelná bilance
(konvertor nemá palivo, šrot teplo spotřebuje). Elektropec: worldsteel
(https://worldsteel.org/about-steel/what-is-steel/, staženo 2026-12-05):
*„the EAF route produces steel using mainly recycled steel and electricity“*,
*„Steel made in an EAF uses electricity to melt recycled steel.“* a
*„other sources of metallic iron such as direct-reduced iron (DRI) or hot
metal can also be used in the EAF route“* — tedy „almost entirely“, ne
„only“. ✅

### S44 — co je šrot
Definice. ✅

### S45 — „America's steel has been piling up for well over a century.“
USA největší výrobce oceli od ~1890; dnes čistý vývozce šrotu (13–18 Mt/rok
2021–2025, dovoz ~5 Mt; USGS MCS 2026,
https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-iron-steel-scrap.pdf). ✅

### S45 — „Much of China's was made in the last twenty-five years, and it's still in use.“
*Počítáno:* Čína vyrobila 2001–2025 ~17,5 Gt surové oceli (worldsteel),
1950–2000 ~1,9 Gt → **~90 %** kumulativní výroby je z posledních 25 let
(i při dvojnásobné chybě starší řady přes 80 %). worldsteel blog 2024:
šrotu přibude *„driven mainly by the steel used in the rapid industrialisation
of China in the first decade of the 21st century becoming available“*
(https://worldsteel.org/media/blog/2024/blog-scrap-and-the-steel-industry/);
průměrná životnost 40 let. ✅

### S46 — „You can't recycle a tower block while people are still living in it.“
Ilustrace. ✅

### S47 — „once copper is in the steel, ordinary steelmaking can't get it back out“
Daehn, Cabrera Serrenho & Allwood, ES&T 51(11):6599 (2017): měď *„cannot
currently be removed commercially once in the melt“*
(doi:10.1021/acs.est.7b00997; https://www.eng.cam.ac.uk/news/future-global-steel-recycling).
Měď je ušlechtilejší než železo, oxidací neodejde. „Wiring from old cars and
machines“ je hlavní zdroj podle téže studie. ✅

### S48 — „Even a little makes steel crack when it's rolled hot … harder to keep it clean.“
Táž studie: nad ~0,1 % Cu povrchová *hot shortness* při válcování za tepla
(z výtahu); hromadí se s recyklací, řeší se ředěním primárním železem. ✅

### S49 — „the world can't make all its steel from old steel alone“
IEA, *Iron and Steel Technology Roadmap* (2020): *„scrap cannot fulfil the
sector's raw material input requirements alone because steel production
today is higher than when the products that are currently being recycled
were produced“*; podíl šrotu na kovové vsázce **32 % → 45 %** do 2050
(https://iea.blob.core.windows.net/assets/eb0c8ec1-3665-4959-97d0-187ceca189a8/Iron_and_Steel_Technology_Roadmap.pdf).
worldsteel: i 900 Mt šrotu v 2050 *„is nowhere near sufficient“*.
Rozlišení: *dostupný* šrot ~630 Mt/rok (BIR, výtah) × *podíl oceli z EAF*
30,3 % × *podíl šrotu na vsázce* ~32 %. Číslo „about a third“ je
obhajitelné jen jako **podíl šrotu na kovové vsázce**, ne „třetina oceli se
dělá ze šrotu“. ✅

### S50 — „So the world still needs new iron, made from ore.“
IEA: rudný kov ~70 % vstupů. ✅

## 10. Vysoká pec a emise

### S51 — „Iron ore is iron locked together with oxygen … For centuries, that something has been carbon, in a blast furnace.“
Oxidy železa, redukce uhlíkem/CO. Vysoké pece v Evropě od 12.–13. století
(Lapphyttan), v Číně od 1. stol. n. l.; koks od 1709 (Darby)
(https://en.wikipedia.org/wiki/Blast_furnace). ✅

### S52 — „That's where most of the industry's emissions come from: turning ore into iron. Not in the converter.“
Columbia CGEP, tab. 1 (Orth et al. 2007), kg CO₂/t: vysoká pec 1 514,
aglomerace 276, koksovna 101, pelety 46, **konvertor 229**, celkem 2 225.
*Počítáno:* výroba železa **~88–90 %**, konvertor **~10 %**. Většina oceli
světa jde touto cestou, takže i „most of the industry's emissions“ sedí. ✅

### S53 — „They stand side by side, and the molten iron goes straight from one to the other.“
V integrovaném závodě; železo se vozí torpédovými vozy, ale tekuté.
Zjednodušení přijatelné. ✅

### S54 — „It's one half of a system that's centuries older.“
Viz S51. ✅

### S54 — „And you can't replace one half on its own.“
thyssenkrupp Duisburg: přímá redukce 2,5 Mt/rok + **dva elektrické tavicí
agregáty, jejichž tekuté železo jde do stávající kyslíkové ocelárny**
(https://www.thyssenkrupp-steel.com/en/company/nextgenerationsteel/nextgenerationsteel.html,
výtah). Vysoká pec se tedy nahradit dá a konvertor zůstane — jen je to
drahé a pomalé (start odložen na 2029). ⚠️ → `And it's hard to replace one
half / on its own.` (Teze S64 „chained to the blast furnace“ dnes platí.)

### S55 — „more than two tonnes of carbon dioxide for every tonne … under three quarters of a tonne“
WSIF 2026 s. 6 (data 2024): **BF-BOF 2,34**, **šrot-EAF 0,69** t CO₂/t,
DRI-EAF 1,47; svět 1,92. Metodika: *„includes all Scopes (1, 2, and some
scope 3)“*, tedy i elektřina ze sítě; nezahrnuje těžbu a dopravu šrotu.
V CO₂e 2,66 / 0,71 — obojí sedí na „more than two“ a „under three
quarters“. ✅

### S56 — „The scrap was made from ore once. Its carbon was released decades ago.“
Průměrná životnost 40 let (worldsteel). Argument o alokaci je férový. ✅

### S57 — „Today that's done mostly with natural gas.“
Midrex, *World Direct Reduction Statistics 2025*: svět **151,0 Mt**,
*„approximately 65.1% of the DRI produced was natural gas-based … 34.9% was
coal-based“*; Indie 58,8 Mt, z toho 49,9 Mt uhlím
(https://www.midrex.com/world-dri-statistics/world-dri-production-reaches-151-0-mt-in-2025/Midrex-STATS-book-2025-FINAL.pdf).
Globálně platí (dvě třetiny); Indie, největší výrobce, je výjimka. ✅

### S57 — „Use hydrogen instead, and what comes out is water.“
Fe₂O₃ + 3 H₂ → 2 Fe + 3 H₂O. ✅

### S58 — „The iron comes out solid, as a grey sponge, and goes straight into an electric furnace. No blast furnace. No converter.“
Houbové železo, porézní, pevné; u projektů Stegra, HYBRIT a Salzgitter SALCOS
jde do EAF. (thyssenkrupp ho taví a dává do konvertoru — viz S54.) ✅

### S59 — „Sweden and Germany are building plants like this.“
Stegra Boden (Švédsko) ve výstavbě; Salzgitter SALCOS 1. etapa (Německo,
DRI + EAF) ve výstavbě, start 2027; thyssenkrupp Duisburg ve výstavbě. ✅

### S59 — „hydrogen takes enormous amounts of clean electricity“
Vogl, Åhman & Nilsson, J. Clean. Prod. 203 (2018): H2-DRI-EAF *„3.48 MWh of
electricity per tonne of liquid steel“* (výtah,
https://lup.lub.lu.se/record/288b0d3b-8e3b-4cf6-994a-d36ff8597726). ✅

### S59 — „the first big plants keep slipping“
Stegra: původně 2024 (GMK, 1. 10. 2026: výroba *„not … until early 2027“*,
náklady +10 mld. SEK, výměna CEO; SteelOrbis 26. 11. 2026: chybí ≥ 2 mld.
USD). thyssenkrupp: z 2027 na **2029** (SteelOrbis 10. 11. 2026). Salzgitter:
1. etapa z konce 2025 na 2027, další etapy odloženy. HYBRIT demo v Gällivare:
cíl 2026, investiční rozhodnutí stále chybí (Reuters 15. 6. 2026).
ArcelorMittal zrušil oba německé projekty (6/2025). ✅ (spíš mírně řečeno)

### S60 — koksovny, celý systém, ocelárny na desítky let
Kampaň vysoké pece 15–20 let, závody desítky let. ✅

## 11. Linec dnes a závěr

### S61 — „Linz … is now installing an electric arc furnace, due to start in 2027.“
voestalpine greentec steel: *„will go into operation as planned in the
first half of 2027“* (https://www.voestalpine.com/greentecsteel/en/); EAF 1
plánována na **únor 2027**; GMK 22. 9. 2026: hlavní zařízení dodáno a
montuje se. Elektropec **nahrazuje vysokou pec č. 5**
(https://www.voestalpine.com/stahl/en/Stories/Blast-Furnace-5-again-blown-in);
Linec ~1,6 Mt/rok, investice celkem ~1,5 mld. EUR. ✅

### S62 — „Another one is going into Donawitz, the other half of LD.“
SteelOrbis 13. 10. 2026: instalace v Donawitz *„largely completed on
schedule“*, studené zprovoznění, první tavby 1. pol. 2027; ~0,85 Mt/rok. ✅

### S63 — „has been slipping for four years“
WSIF 2021–2026, svět oxygen: **2020 73,2** · 2021 70,8 · **2022 71,5** ·
2023 71,1 · 2024 70,4 · **2025 69,4 %**. Pokles tři roky po sobě (od 2022);
2022 byl nárůst. ❌ → `has slipped three years in a row.`

### S63 — „Still about seven tonnes in ten, but falling.“
69,4 %. ✅

### S64 — shrnutí teze
Platí pro dnešek (viz nuance u S54). ✅

### S65 — „The steel going into the world today is the scrap of the 2070s.“
worldsteel: *„ranges from a few weeks for steel packaging to up to 100 years
for buildings and infrastructure, we estimate that the average lifespan of
a steel product is 40 years“*; Steel Manufacturers Association uvádí ~30 let
(Čína ~25, výtah). Dnešní ocel → průměrně šrot kolem **2065**; 2070. léta
jen pro stavby. ⚠️ → `is the scrap of the 2060s and beyond.`

### S66 — „Cleaner steel costs more.“
ICCT (8/2026): vodíková H2-DRI-EAF v USA o **24–34 %** dražší než BF-BOF
(https://theicct.org/publication/estimating-green-steel-production-costs-us-aug26/);
Argus (1/2025): o 544 EUR/t dražší (výtah). Šrot-EAF ale bývá levnější —
věta míří na „novou“ čistou ocel, v kontextu S57–S59 sedí. ✅

---

## Ověřit těsně před nahráním (rychle se mění)

1. **voestalpine Linec/Donawitz** — zda platí start „1. pololetí 2027“
   (případně první tavba v Donawitz už proběhla — pak S61–S62 přepsat
   do minulého času). https://www.voestalpine.com/greentecsteel/en/
2. **Stegra** — financování „do poloviny prosince 2026“; při krachu nebo
   zastavení stavby je „keep slipping“ slabé. Totéž HYBRIT (investiční
   rozhodnutí), thyssenkrupp (vodíkový tendr), Salzgitter (start 2027).
3. **worldsteel 2025 data** — Čína a USA jsou v WSIF 2026 odhady („e“);
   v lednu 2027 vyjde předběžná statistika za 2026 — kdyby video vyšlo
   až potom, přepočítat S01, S02, S38, S40, S41, S63.
4. **Čína a 15 %** — nový pětiletý plán (15. pětiletka 2026–2030) může
   vyhlásit nový cíl EAF; pak S43 doplnit.
5. **CO₂ intenzity** (S55) — worldsteel vydává *Sustainability Indicators*
   ročně; ověřit, zda nevyšla data za 2025 s jinými čísly.
