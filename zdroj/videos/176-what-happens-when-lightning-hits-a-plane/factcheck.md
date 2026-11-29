# Fact check — 176 What Happens When Lightning Hits a Plane?

## Kolo 1 (2026-11-27, nad v0.2) — uživatel, `zpetna vazba 0.2.txt`

Legenda: ✅ potvrzeno · ✏️ zpřesněno ve v0.3 · ❌ opraveno ve v0.3.
Čísla scén jsou z v0.2. Ve v0.3 zůstala stejná, nové scény mají
písmeno (S22b, S28b, S51b).

| scéna | tvrzení | zdroj | závěr |
|---|---|---|---|
| S01 | zásah ~1× ročně | FAA (1–2× ročně), Airbus (1× za 3 000 h), FSF (1× za 1 000 h) | ✏️ průměr, ne každé letadlo: *A typical passenger jet… about once a year, on average* |
| S06 | záblesk, rána, let pokračuje | | ✅ typický průběh (ne každý) |
| S07 | 200 000 A | SAE ARP5412 | ✅ dosažitelné, typický proud je výrazně nižší |
| S10–S12 | raketa s měděným drátem | ICLRT Camp Blanding | ✅ |
| S13–S17 | zhuštění pole na hrotech, obousměrný výboj | | ✅ přijatelné zjednodušení |
| S18 | ~90 % zásahů spustí letadlo | Flight Safety Foundation, *Aviation Safety World* 06/2010 | ✅ |
| S19 | mrak, stoupání/klesání, kolem nuly | | ✅ |
| S20 | bez bouřky v okolí | JGR: ~40 % hlášených zásahů bez bouřky v bezprostřední oblasti | ✏️ *in the immediate area*; „often“ ponecháno (40 %) — **ověřit v kole 2** |
| S21–S22 | Apollo 12, 14. 11. 1969, 36,5 s a 52 s, John Aaron, SCE→AUX | NASA | ✏️ *lost most of their instruments* nepřesné → *electrical systems went haywire*; druhý zásah doplněn. **Ponecháno, že blesk spustila raketa sama**, je to důvod scény (NASA: vehicle-triggered) |
| S23–S28 | proud teče jen po vnějšku | FAA (Lessons Learned, AC 25.954-1) | ❌ teče pláštěm **i vnitřní konstrukcí**, magnetické pole indukuje napětí v kabeláži → S25, S28 přepsány, **S28b** nová (elektronika) |
| S26–S27 | posouvání bodu úderu | Airbus Safety First: *swept strokes*, až ~20 dílčích bodů | ✅ |
| S29–S30 | auto chrání plech, ne pneumatiky | | ✅ |
| S31–S32 | zóny, test 200 kA | SAE ARP5414/5412 | ✏️ 200 kA je nejtvrdší test pro nejexponovanější místa, zóny mají různé průběhy |
| S33 | prohlídka před dalším letem | Airbus Safety First | ✏️ někdy omezený počet letů před úplnou prohlídkou → *before it returns to normal service* |
| S34 | bouřkám kvůli turbulenci a kroupám | | ✅ |
| S36 | *wings are mostly fuel tanks* | | ✏️ *much of their fuel in tanks inside the wings* |
| S37–S39 | Pan Am 214: 8. 12. 1963, 707-121 N709PA, vyčkávání u Elktonu, nádrž č. 1 (rezervní), levé vnější křídlo, 81 obětí | CAB 1965 (primární), FAA Lessons Learned | ✅ |
| S40 | přesné místo vznícení neurčeno | CAB | ✅ |
| S42 | pospojování → proud nemůže přeskočit | FAA AC 25.954-1 | ❌ bonding dává proudu **řízenou cestu**, není to univerzální zákaz přeskoku → přepsáno |
| S43 | pojistky větrání, stínění kabeláže | FAA | ✏️ méně absolutně |
| S44–S46 | TWA 800 → dusík všude | FAA: SFAR 88 / § 25.981 (2001, zdroje vznícení), FTFR (2008, hořlavost) | ❌ tři různé věci; TWA 800 jmenovat, pak pravidla, pak **some** modern airliners; „jiskra nestačí“ → *much harder to ignite* |
| S47–S48 | letadla přestala být hliníková | | ✏️ *the newest planes… mainly of aluminium* |
| S49 | 787 ~50 % kompozitu hmotností | Boeing | ✅ (A350 „similar“ — **ověřit v kole 2**) |
| S50 | vlákna vedou, pryskyřice ne | | ✅ |
| S51 | jiskry mezi šrouby v nádrži | FAA (výboj na hranách vláken) | ✏️ riziko u **nechráněné** konstrukce, ne každý zásah → S51 + **S51b** (návrat k S35) |
| S52–S53 | měděná síťka pod lakem | Airbus Safety First (kovové fólie a pásky) | ✏️ *beneath the outer surface*; **ověřit v kole 2**: síťka i na trupu 787? tloušťka „thinner than paper“? |
| S54 | *every fastener* | FAA AC 25.954-1 | ❌ jen **kritické** spojovací prvky, některé zapuštěné a zalité tmelem |

## Kolo 2 (2026-11-27, nad v0.3) — uživatel, `zpetna vazba 0.3.txt`

Neuzavřené z kola 1:

| scéna | závěr |
|---|---|
| S20 | ✅ ~40 % **pilotem hlášených** zásahů bez bouřky v bezprostřední oblasti (JGR, *Aircraft Charging and its Influence on Triggered Lightning*). *Often* ponecháno. Neznamená to, že nebyla elektricky aktivní oblačnost |
| S49 | ✅ A350 ~53 % konstrukční hmotnosti z kompozitů (GAO), 787 ~50 % |
| S53 | ❌ „fine mesh of copper across the wings and the body, thinner than paper“ **nemá zdroj** ve všech třech detailech. IEEE Spectrum: kovová síťka přes celý povrch kompozitních křídel 787; technická dokumentace 787: v různých oblastech hliníková fólie, hliníková síťka i měděná fólie → *a fine metal mesh* na křídlech + *foils and strips* jinde |
| S41–S45 | ✏️ dvě etapy: **po Pan Am 214** prosinec 1963 upozornění FAA, únor 1964 bonding přístupových panelů nádrží, ochrana proti propálení surge tanků, později ochrana větrání, minimální tloušťka pláště nad nádržemi; **po TWA 800** 2001 zdroje vznícení (SFAR 88 / § 25.981), 2008 snížení hořlavosti (FTFR) |

Přeformulované ve v0.3:

| scéna | závěr |
|---|---|
| S01, S07, S18, S19 | ✅ (Airbus 1× za 3 000 h; 200 kA; 90 % JGR; 5 000–15 000 ft, stoupání/klesání, kolem nuly) |
| S22 | ✅ 36,5 s a 52 s |
| S22b | ✏️ systémy neobnovila posádka sama: **John Aaron** z řídicího střediska → SCE to AUX, posádka přepnula |
| S25, S28 | ✅ (Airbus: proud konstrukcí, pospojování) |
| S28b | ✏️ *electromagnetic fields* místo *magnetic field*; *designed and tested to withstand* |
| S32 | ✏️ 200 kA = nejvyšší standardní zkušební proudová složka |
| S35 | ✏️ *The danger is a spark* příliš kategorické (blesk škodí i elektronice a konstrukci) |
| S42 | ✏️ bonding **snižuje rozdíly potenciálu**, nezaručuje nulu oblouků; ne *every* |
| S43 | ❌ *vents designed so a flame can't get in* — FAA: výstupy mimo zóny přímého zásahu, flame arrestors **kde je třeba** a s prokázanou účinností (tlaková vlna jimi může projít) |
| S44 | ✅ TWA 800: vznícení směsi v nádrži, zdroj neurčen, nejpravděpodobněji porucha měření paliva (FQIS) a oblouk |
| S45–S46 | ✏️ etapy 2001 a 2008; dusík není povinný všude, předpisy připouštějí i jiné prostředky |
| S48 | ✏️ hliník nezmizel → *a new generation… composites for much of their structure* |
| S51 | ✏️ FAA *edge glow*: průraz pryskyřice na hranách vláken, jiskření u spojovacích prvků |
| S54 | ✏️ úzké tolerance, tmel **kde je třeba**; dusík bez dojmu, že všude |
| S56 | ✏️ rozpor s S34 (bouřkám se piloti vyhýbají) → *Avoiding storms helps. But it can't eliminate the risk* |
| S57 | ✏️ *don't just ask whether* |
| S58–S60 | ✅ |

Kolo 2 tím uzavřeno. **Po rozšíření (v0.5) projde fact checkem každá nová věta**,
zvlášť historie 1963–1964 (S41–S43) a tři hrozby pro nádrž.

## Kolo 4 (2026-11-27, nad v0.5) — uživatel, `zpetna vazba 0.5.txt`

Rozšíření **potvrzeno**, scénář je fakticky připravený pro storyboard.
Doplňuje kolo 3:

| scéna | závěr |
|---|---|
| S25b | ✅ Airbus |
| S25c | ✅ FAA *Lightning Protection of Aircraft Handbook* (Fisher, Plumer): špatné pospojování → oblouk mezi částmi a poškození. ✏️ *has to jump the gap* → *can force the current to arc across a gap* |
| S28c | ✏️ Airbus: software *manages* corrupted data → *detect and manage* |
| S41b | ✅ FAA Lessons Learned: technická komise, v lednu 1964 vymezený rozsah výzkumu |
| S41c | ✅ Federal Register 11. 8. 1967, nový § 25.954: palivový systém navržen tak, aby se zabránilo zapálení par přímými zásahy v místech s vysokou pravděpodobností, posunutými zásahy a korónou/streamery u výstupů větrání. Věta ve scénáři je přijatelné shrnutí |
| S42 | ✅ FAA: přímý zásah může potah lokálně roztavit a prorazit; ~0,080″ jako minimální tloušťka hliníku proti propálení; *in exposed areas* je podstatné |
| S42b | ✅ FAA: rozdíly napětí a jiskření mezi nedostatečně propojenými součástmi |
| S42c | ✏️ proud v potrubí ≠ indukované přepětí v kabeláži → rozděleno |
| S43 | ✅ FAA: u 707 i dodatečná trubka s pojistkou proti plameni |
| S51–S51b | ✅ EASA: delaminace, výboje na hranách a u spojovacích prvků jako možné zdroje zapálení |
| S53 | ✅ IEEE Spectrum (síťka přes kompozitní křídla 787), NTSB (síť pro zpětný proud, vodivé prvky v trupu) |
| S54 | ✅ tolerance otvorů, materiál, povrchová úprava, montáž, tmel |

Změny ve v0.6: S25c, S28c, S42c. **Fact check uzavřen.**

## Kolo 3 — rozšíření v0.5 (2026-11-27): nové věty a jejich zdroje

Zdroje: **[A]** Airbus *Safety First*, „Lightning strikes“, listopad 2023
(PDF, přečten celý); **[FR]** Federal Register 83 FR 47548, 20. 9. 2018,
Amdt. 25-146 (konečné pravidlo § 25.954, přečteno celé); **[W]** Wikipedie
*Pan Am Flight 214* (oldid 1372567974; odkazuje na zprávu CAB, FAA Lessons
Learned a NYT). FAA weby (Lessons Learned, AC 25.954-1) nástroji vracejí
**403**, primárně z nich ověřit nešlo.

| scéna | věta | zdroj | stav |
|---|---|---|---|
| S25b | každá část musí být spojená s další; panely, dveře, pohyblivé plochy pospojované kovovými pásky nebo spojovacími prvky | [A] *„All components of the aircraft structure (metallic or composite) must be bonded together with bonding leads or with fasteners to ensure electrical continuity“* | ✅ (dveře a pohyblivé plochy = „all components“, můj výklad) |
| S25c | kde je spojení špatné, proud přeskočí mezeru a tam pálí, dělá důlky nebo jiskří | [A] nepřímo: pospojování *„will enable the lightning current to travel through the aircraft structure without creating significant damage“* | ⚠️ **fyzikální odvození, ne citace** — ověřit |
| S28c | redundance, oddělení kopií, stínění a pravidla vedení kabelů, přepěťová ochrana, software odmítá poškozená data | [A] výčet *„System redundancy / Physical and electrical segregation… / shielding and over-shielding, and specific routing rules / … lightning surge arrestors… / Management of corrupted data by system software“* | ✅ téměř doslova |
| S41b | do měsíce FAA zřídila technickou komisi pro ochranu palivových systémů před bleskem | [W] *„one month after the crash“*, ref. FAA Lessons Learned; dopis FAA 6. 1. 1964 *„Program for Investigation of Aircraft Lightning Protection Measures“* | ⚠️ jen přes [W] |
| S41c | 1967 v předpisech: palivový systém musí být navržen tak, aby blesk nezapálil páry | [FR] *„Section 25.954, adopted in 1967, required protection of the airplane from the effects of lightning“*; [W] *„must be designed to prevent the ignition of fuel vapor within the system by lightning strikes“* | ✅ rok primárně, znění přes [W] |
| S41d | tři cesty k palivu | struktura od uživatele; [FR] § 25.954(b) jmenuje přímé zásahy, posunuté zásahy, indukované/vedené přechodové jevy | ✅ jako rámec |
| S42 | v místě úderu blesk taví kov, může propálit díru; potah nádrží v exponovaných místech dost silný | [A] *„Burns, pitting, holes, and melt marks on the aircraft skin“*; [W] po nehodě zvýšena minimální tloušťka hliníkového potahu křídla; AC 20-53 (1967): hliník ≥ 0,080″ | ✅ |
| S42b | pospojování víček, krytů a armatur se strukturou snižuje rozdíly napětí | [W] pospojování *filler caps, drain valves, access panels*; kolo 2 (FAA) | ✅ |
| S42c | trubky a vodiče vedoucí do nádrže chráněné, aby přepětí po nich nepřeskočilo uvnitř | [FR] § 25.954(b)(3) *„Lightning-induced or conducted electrical transients“*; systémy = *„tubing, components, and wiring that penetrate, connect to, or are located within a fuel tank“* | ✅ |
| S43 | výstupy větrání mimo pravděpodobná místa úderu, pojistky proti plameni kde je třeba | kolo 2 (FAA AC 25.954-1, podle uživatele); [W] po nehodě *fuel-vent flame arrestors* | ✅ přes kolo 2 |
| S54 | dusík vypuštěn | — | (opakoval S46) |

**Nepoužito, protože to nejde potvrdit:** směrnice FAA z **února 1964**
(bonding přístupových panelů). [W] u února 1964 uvádí jen studii
bezpečnosti paliv (CRC) a slyšení CAB; bonding, pojistky a tloušťka
potahu jsou u [W] *po* zprávě CAB, bez data. Konkrétní AD z února 1964
má jen sekundární airtraveler.club. Kdyby šlo dohledat číslo AD,
vrátit se k tomu.

**Pozor na S16–S17:** [A] obr. 4 popisuje případ, kdy se výboje z letadla
**připojí k blížícímu se přirozenému výboji**; S16–S17 popisuje případ,
kdy ho letadlo **zahájí** (těch ~90 %). Oba existují, scénář mluví o tom
druhém — v pořádku, jen to nesmí kreslit diagram podle obr. 4.

## Zdroje

- [FAA Lessons Learned — Pan Am 214](https://www.faa.gov/lessons_learned/transport_airplane/accidents/N709PA)
- [CAB Aircraft Accident Report, Pan Am 214](https://www.faa.gov/sites/faa.gov/files/Elkton707_AccReport.pdf)
- FAA AC 25.954-1 (ochrana palivových systémů před bleskem)
- FAA Fuel Tank Flammability Reduction (2008), SFAR 88 / § 25.981 (2001)
- [Airbus Safety First — Lightning strikes](https://safetyfirst.airbus.com/lightning-strikes/amp)
- [Flight Safety Foundation, Aviation Safety World 06/2010](https://flightsafety.org/wp-content/uploads/2016/11/asw_jun10_p18-23.pdf)
- [NWS — lightning and planes](https://www.weather.gov/safety/lightning-planes)
- NASA — Apollo 12 lightning (36,5 s a 52 s, SCE to AUX)
- Boeing — 787 (50 % kompozitů hmotností)
- [Science News — Like a Bolt from Above (ICLRT)](https://www.sciencenews.org/article/bolt-above)
- [JGR — Aircraft Charging and its Influence on Triggered Lightning](https://agupubs.onlinelibrary.wiley.com) (40 % bez bouřky, 90 % iniciováno)
- [GAO](https://www.gao.gov) — A350 53 % kompozitů
- [IEEE Spectrum](https://spectrum.ieee.org) — kovová síťka na křídlech 787
- [LII — 14 CFR § 25.981](https://www.law.cornell.edu/cfr/text/14/25.981)
- NASA Science — Apollo 12
- [Airbus Safety First, Lightning strikes (11/2023, PDF)](https://mms-safetyfirst.s3.eu-west-3.amazonaws.com/pdf/safety+first/lightning-strikes.pdf)
- [Federal Register 2018-20174, § 25.954](https://www.govinfo.gov/content/pkg/FR-2018-09-20/html/2018-20174.htm)
- [Wikipedia: Pan Am Flight 214](https://en.wikipedia.org/wiki/Pan_Am_Flight_214)
