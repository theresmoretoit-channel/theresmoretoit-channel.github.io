# 180 — fact check

Ověřeno 2026-11-30 proti `script 0.2.md` (67 scén, `script.md` je jeho
kopie). Značky: **[P]** primární zdroj, **[S]** sekundární, **[V]** vlastní
výpočet nebo úvaha. Čísla v hranatých závorkách odkazují na seznam zdrojů
na konci. Storyboard zatím neexistuje, takže obraz se posuzuje jen jako
upozornění dopředu (oddíl „Pozor na obraz“).

**Souhrn: ❌ 0, ⚠️ 2** (S09 „after almost fifty years, it has reached
interstellar space“ zní, jako by tam dorazil teprve teď, ale je tam od
2012; S64 Bracewellovy sondy nejsou náhrada rádia, nesou ho s sebou).
K tomu **3 upozornění na obraz** (S20–S21, S28, S65). Ostatní ✅ nebo jde
o úvahu či hypotetický scénář, ne o tvrzení.

**Hlavní zjištění:**

- Všechna čísla v první minutě sedí a jsou přepočitatelná: 1 světelný den
  NASA potvrdila na 18. 11. 2026 [1], efemerida JPL Horizons ukazuje, že
  se vzdálenost od Země **už pod světelný den nevrátí** (viz S10), α Cen
  je 1 596 světelných dní, Voyager by tam letěl ~77 000 let.
- Starshot má primární tiskovou zprávu z 12. 4. 2016 se všemi čísly
  scénáře (gram, 20 % c, ~20 let, průlet) [5].
- Bracewellův článek z roku 1960 je dostupný ve skenu [13]; jeho sondy
  jsou vybavené **rádiovými vysílači** — scénář to v S64 zjednodušuje
  na protiklad „rádio, nebo sondy“.

---

## S01–S06 — úvod

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01–S03 | imagine a planet with atmosphere, maybe water, maybe life | hypotetický scénář | ✅ úvaha |
| S04–S05 | can't climb into a spacecraft; nearest star so far that first explorers probably won't be people | [V] plyne z S07–S11; předpověď, ne tvrzení | ✅ úvaha |
| S06 | no spacecraft has ever run an entire scientific mission with no one to ask | [V] každá dosavadní mise má spojení se Zemí a pozemní tým; i Voyager dostává povely [3]. Autonomní jsou jen dílčí úkony (S39–S41, S52). | ✅ |

## S07–S13 — vzdálenost

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S07 | nearest star system to the Sun is Alpha Centauri, just over four light-years | [P] Proxima Centauri (člen soustavy α Cen) 4,24 ly [1]; [V] α Cen A/B z paralaxy ~747 mas: 1/0,747 = 1,339 pc × 3,2616 = **4,37 ly**. Oboje „just over four“. | ✅ |
| S08 | light needs more than four years | [V] z definice světelného roku, 4,24–4,37 let | ✅ |
| S09 | Voyager 1, launched in 1977 | [P] start 5. 9. 1977 [4] | ✅ |
| S09 | the fastest spacecraft escaping the Solar System | [P] heliocentrické rychlosti 18. 11. 2026 z JPL Horizons [2]: **Voyager 1 16,92 km/s**, Voyager 2 15,05, New Horizons 13,53, Pioneer 10 11,82, Pioneer 11 11,06. NASA: 17,0 km/s (2024) [4]. Parker Solar Probe je rychlejší, ale zůstává na oběžné dráze kolem Slunce, takže formulace „escaping“ ho správně vylučuje. | ✅ |
| S09 | after almost fifty years | [V] 5. 9. 1977 → listopad 2026 = 49,2 roku | ✅ |
| S09 | **it has reached interstellar space** | [P] heliopauzu překročil **25. 8. 2012** [4], tedy po 35 letech. Ve spojení „After almost fifty years, it has reached…“ to zní, jako by tam dorazil teprve teď. Vzniklo slitím dvou vět. | ⚠️ |
| S10 | In November 2026, it passed one light-day from Earth | [P] NASA: *„on Wednesday, Nov. 18, 2026, at 5:16:07 a.m. EST“*, ~26 mld. km [1]. [V] 1 světelný den = 86 400 s × 299 792,458 km/s = 25,90 mld. km = **173,14 au**. [P] Horizons, vzdálenost od Země [2]: 173,00 au (10. 11.) → 173,16 au (20. 11.). **Past ověřena:** vzdálenost od Země kolísá s oběhem Země (do jara se zmenšuje), ale minimum 29. 4. 2027 je **173,31 au**, tedy nad hranicí — pod světelný den se už nevrátí. Od Slunce ho NASA/EarthSky čekají až ~4. 2. 2027 [S]; scénář správně říká „from Earth“. | ✅ |
| S10 | Alpha Centauri is about sixteen hundred times further | [V] 4,37 × 365,25 = **1 596** světelných dní (Proxima 4,24 → 1 549) | ✅ |
| S11 | at its speed, more than seventy thousand years | [V] 4,37 ly × 9,4607·10¹² km = 4,134·10¹³ km ÷ 16,92 km/s = 2,443·10¹² s = **77 400 let** (k Proximě 75 100). Voyager k α Cen neletí (míří ke Gliese 445, kolem které projde za 40 000 let [1]), ale scénář říká „at its speed“, tedy hypoteticky. | ✅ |
| S12 | many times longer than the whole of recorded history | [V] písmo ~3 200 př. n. l., psané dějiny ~5 200 let; 77 400 ÷ 5 200 ≈ **15×** | ✅ |
| S13 | probe would need to slow down, study the system, send results home | [V] úvaha | ✅ |

**Navržené znění S09** (Voyager je v mezihvězdném prostoru, netvrdí se,
kdy tam dorazil):
```
Voyager 1, launched in 1977,
is the fastest spacecraft
escaping the Solar System.
After almost fifty years,
it is out in interstellar space.
```

## S14–S22 — posádka, stroje, Starshot

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S14–S15 | food, water, oxygen, radiation, medical care, mental health; journey lasting thousands of years → generations or technology we don't have | [V] rychlostí Voyageru desítky tisíc let (S11), takže „thousands“ je spíš opatrné | ✅ |
| S16–S18 | robots don't need air or food; survive places that would kill a person almost at once; can be much smaller | [V] obecně známé (vakuum, radiace u Jupiteru, povrch Venuše) | ✅ |
| S19 | In 2016, Breakthrough Starshot proposed probes weighing about a gram | [P] tisková zpráva *„New York – Tuesday, April 12“* (55. výročí Gagarina, tedy 2016), *„Nanocrafts are gram-scale robotic spacecrafts“* [5] | ✅ |
| S20 | huge lasers on Earth push them on thin sails | [P] pozemní laserové pole *„the 'light beamer'“* až 100 GW, lightsail z tenkých metamateriálů [5]; *„ground-based light beamer“* [6] | ✅ |
| S20 | to a fifth of the speed of light | [P] *„These could fly at 20 percent of light speed“* [5]. Pozn.: dnešní stránka projektu uvádí *„up to 100 million miles an hour“* [6], [V] = 44 700 km/s = **15 % c**. Scénářové „would“ a „could“ označují návrh, ne hotovou věc. | ✅ |
| S20 | they could reach Alpha Centauri in just over twenty years | [P] *„within about 20 years of its launch“* [5], *„in just over 20 years from launch“* [6]; [V] 4,37 ÷ 0,2 = **21,9 let** (+ 4,4 roku, než dorazí signál) | ✅ |
| S21 | couldn't stop; races through; brief moment | [P] *„A possible fly-by mission“* [5][6]; [V] při 0,2 c urazí 1 au za 1,496·10⁸ ÷ 59 958 km/s = **42 min** | ✅ |
| S22 | Starshot doesn't provide a way to slow down | [P] základní koncept je průlet [5][6]. Brzdění (fotonové, magnetickou plachtou) existuje jen jako samostatné studie mimo plán Starshotu [S]. | ✅ |

## S23–S31 — co zjistíme na dálku

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S23 | rovers drive across Mars | [P] Perseverance [11], Curiosity [12] | ✅ |
| S23 | orbiters circle distant planets | obecně (Mars, dříve Saturn a Jupiter). Pozn.: stav Juna je od 9/2025 nejasný [S], takže do obrazu nedávat konkrétní „dnešní“ sondu u Jupiteru. | ✅ |
| S23 | probes have visited asteroids and comets | obecně známé (Rosetta, OSIRIS-REx, Hayabusa) | ✅ |
| S25 | most of what we know about exoplanets comes from watching their light | [V] tranzity, radiální rychlosti, přímé zobrazení i spektroskopie pracují se světlem hvězdy nebo planety; k žádné exoplanetě nic neletělo | ✅ |
| S26 | dip → planet's size and how long its year is | [V] hloubka poklesu = (R_p/R_*)², tedy velikost **vůči hvězdě** (z ní pak absolutní); perioda z opakování tranzitu. Zjednodušení přijatelné. | ✅ |
| S27 | starlight through the atmosphere; molecules absorb different colours | [P] princip transmisní spektroskopie, jak ho popisuje NASA u WASP-39 b [7] | ✅ |
| S28 | JWST has already detected water vapour, CO₂, methane in the air of other worlds | [P] CO₂ WASP-39 b, *„the first clear, detailed evidence for carbon dioxide ever detected in a planet outside the solar system“* [7]; voda WASP-96 b, *„the unambiguous signature of water“* [8]; metan WASP-80 b, *„strong evidence of CH4 at greater than 6σ“* [9]. Všechno horké nebo teplé plynné obry — viz obraz. | ✅ |
| S29 | NASA's proposed Habitable Worlds Observatory; observe Earth-like planets directly; search their air for signs of life | [P] cíl *„identify and directly image at least 25 potentially habitable worlds“*, spektroskopie na biosignatury (kyslík, metan); stále koncept [10] | ✅ |
| S30 | even the best telescope can't show its surface up close | [V] HWO uvidí planetu jako bod, ne disk | ✅ |

## S32–S44 — autonomní vědec

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S32–S33 | hypotetická sonda u cizí hvězdy | scénář | ✅ úvaha |
| S34 | most spacecraft still depend on commands prepared on Earth | [V] sekvence povelů se nahrávají ze Země; i Voyager [3] (příkaz k vypnutí LECP, *„the command sequence needs roughly 23 hours to reach the spacecraft“*). „Most“ nechává prostor pro S39–S41. | ✅ |
| S35 | signal to a star four light-years away takes more than four years, one way | [V] z definice; 4,24–4,37 roku | ✅ |
| S36 | answer would arrive more than eight years later | [V] tam a zpět 8,5–8,7 roku | ✅ |
| S38 | the probe has to decide for itself | úvaha | ✅ |
| S39 | Mars up to twenty-two light-minutes away; nobody can steer a rover live | [V] max. vzdálenost ~401 mil. km ÷ 299 792 km/s = 1 338 s = **22,3 min**; minimum ~55 mil. km = 3,1 min, i tehdy je odezva tam a zpět ≥ 6 min | ✅ |
| S40 | Perseverance plans parts of its own drives, picking a path between rocks it sees for itself | [P] AutoNav *„makes 3D maps of the terrain ahead, identifies hazards, and plans a route around any obstacles without additional direction from controllers back on Earth“*; cíle zadávají lidé [11]. „Parts of its own drives“ přesně sedí. | ✅ |
| S41 | Curiosity can choose some of its own targets; software picks a rock and fires a laser at it without waiting for Earth | [P] AEGIS: *„selects a target and directs ChemCam pointing, typically before the Navcam images are transmitted to Earth“*; od května 2016 rutinně; většinu cílů dál vybírají vědci [12]. „Some“ je správná výhrada. | ✅ |
| S42–S44 | interstellar probe would need more; an autonomous scientific laboratory | úvaha | ✅ úvaha |
| S42b | probe would have to be run by AI, probably far more advanced than today's, able to make its own decisions; without it could hardly work on its own | úvaha, výslovně v podmiňovacím způsobu (*would*, *probably*). Plyne ze S35–S38: zpoždění > 8 let tam a zpět vylučuje řízení ze Země. Dnešní autonomie (AutoNav, AEGIS, S40–S41) je úzká a předem naprogramovaná, takže „far more advanced“ je odhad, ne tvrzení o konkrétní technologii. Přidáno po poslechu draftu 1. | ✅ úvaha |

## S45–S55 — přežití

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S46 | decades, centuries or longer; no one to fix it | [V] Starshot ~22 let (S20), pomalejší sonda staletí až desítky tisíc let (S11) | ✅ |
| S47–S48 | redundancy; radiation and dust; long-lasting power | [V] obecné požadavky. Pozn.: Bracewell 1960 píše o svých sondách *„Armoured against meteorites and radiation damage, and stellar powered“* [13] — pěkná shoda, kdyby se hodila. | ✅ |
| S49 | Voyager runs on heat from decaying plutonium | [P] tři RTG typu MHW, 158 W každý při startu [4], *„nuclear-powered“* [3]; palivem je plutonium-238 [S] | ✅ |
| S49 | each year a little less power | [P] *„Both probes lose about 4 watts of power each year.“* [3] | ✅ |
| S50 | engineers keep shutting down instruments and other systems, one by one | [P] 17. 4. 2026 vypnut LECP na Voyageru 1; *„Of the 10 identical sets of instruments that each spacecraft carries, seven have been shut off so far“*; dřív *„shutting off heaters and instruments“*; plán „Big Bang“ vyměňuje skupinu spotřebičů za úspornější [3]. „Instruments and other systems“ pokrývá obojí. | ✅ |
| S51 | a probe at another star: same problem without engineers | úvaha | ✅ |
| S52 | spacecraft check their own health and switch to backups when something fails | [S] standardní „fault protection“ a bezpečný režim; [3] zmiňuje vlastní podpěťovou ochranu Voyageru (*„undervoltage protection“*) | ✅ |
| S53–S55 | repairing damage alone; manufacturing parts from found materials; we are nowhere near | [V] spekulace výslovně označená („more radical idea“, „nowhere near“) | ✅ |

## S56–S67 — mise bez tvůrců a Bracewell

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S56–S62 | hypotetická civilizace a její sondy | scénář | ✅ úvaha |
| S64 | In 1960, the astronomer Ronald Bracewell | [P] R. N. Bracewell, *Communications from Superior Galactic Communities*, Nature 186, 670–671, **28. 5. 1960**; Radioscience Laboratory, Stanford [13]. Radioastronom, „astronomer“ sedí. | ✅ |
| S64 | advanced civilisations might not rely only on radio signals; might send probes to other stars instead | [P] Bracewell reaguje na Cocconiho a Morrisona (rádio z domovské planety) návrhem *„spray some number of suitable stars, say, one thousand, with modest probes“* — jenže tyto sondy *„could contain durable radio transmitters for the purpose of attracting the attention of technologies such as ours“*; výhoda je, že položí *„a stronger signal here than they could with a home-based transmitter handicapped by inverse-square attenuation“* [13]. **Protiklad tedy není rádio × sondy, ale vysílač doma × sonda s vysílačem u cílové hvězdy.** „Not rely only… instead“ je navíc vnitřně nekonzistentní. | ⚠️ |
| S65 | they're often called Bracewell probes | [S] ustálený termín [14] | ✅ |
| S65 | no confirmed example has ever been found | [S] cílená hledání (např. Freitas a Valdes, librační body soustavy Země–Měsíc, Icarus 1980) nic nenašla [14]; žádný potvrzený nález neexistuje. Formulace „confirmed“ nechává prostor pro 181. | ✅ |
| S65 | it's an idea, not an observation | [V] | ✅ |
| S66 | perhaps someone else reached the same conclusion long before us | úvaha; sám Bracewell z toho vyvodil, že máme *„scrutinizing our solar system for signs of probes“* [13] | ✅ úvaha |
| S67 | otázka do komentářů | — | ✅ |

**Navržené znění S64** (drží Bracewellův protiklad: odkud se vysílá):
```
In 1960, the astronomer Ronald Bracewell
suggested that advanced civilisations
might not call out to us from home.
They might send probes
to other stars instead.
```

## Pozor na obraz (pro storyboard)

| scéna | riziko | doporučení |
|---|---|---|
| S20–S21 | Starshot je **koncept** z roku 2016, nic neletí ani není postavené [5][6] | kreslit jako návrh (schéma, čárkovaná trajektorie), ne jako foto hotové plachty nebo laserového pole |
| S28 | molekuly byly zachyceny u **horkých plynných obrů** (WASP-39 b, WASP-96 b, WASP-80 b) [7][8][9], ne u planety podobné Zemi | nespojovat H₂O / CO₂ / CH₄ s modrozelenou planetou z úvodu; buď plynný obr, nebo spektrum bez planety |
| S65 | „No confirmed example“ | žádná „fotka“ sondy, žádné UFO; jen kresba koncepce, ať obraz netvrdí víc než text |

## Výslovnost (pro `pronounce`, ne fakta)

Letopočty 1977, 2016, 2026, 1960. Bracewell („BRASS-well“), Alpha
Centauri, Perseverance, Curiosity — u Kokora poslechem.

---

## Zdroje

1. NASA Science, *Voyager 1: What Is a Light-Day?* (zpráva o dosažení 18. 11. 2026): https://science.nasa.gov/mission/voyager/voyager-1/voyager-1-what-is-a-light-day/
2. JPL Horizons, efemeridy Voyager 1 (−31), Voyager 2 (−32), New Horizons (−98), Pioneer 10 (−23), Pioneer 11 (−24); vzdálenost od Země 10/2026–2/2028 po 10 dnech a heliocentrické vektory 18. 11. 2026, dotaz 2026-11-30: https://ssd.jpl.nasa.gov/horizons/
3. NASA Voyager blog, *NASA Shuts Off Instrument on Voyager 1 to Keep Spacecraft Operating*, 17. 4. 2026: https://science.nasa.gov/blogs/voyager/2026/04/17/nasa-shuts-off-instrument-on-voyager-1-to-keep-spacecraft-operating/
4. NASA Science, *Voyager 1* (start, heliopauza 25. 8. 2012, RTG, rychlost 17,0 km/s k 21. 8. 2024): https://science.nasa.gov/mission/voyager/voyager-1/
5. Breakthrough Initiatives, tisková zpráva k Breakthrough Starshot, 12. 4. 2016: https://breakthroughinitiatives.org/news/4
6. Breakthrough Initiatives, *Breakthrough Starshot*: https://breakthroughinitiatives.org/initiative/3
7. NASA, *NASA's Webb Detects Carbon Dioxide in Exoplanet Atmosphere* (WASP-39 b), 2022: https://science.nasa.gov/missions/webb/nasas-webb-detects-carbon-dioxide-in-exoplanet-atmosphere
8. NASA, *NASA's Webb Reveals Steamy Atmosphere of Distant Planet in Detail* (WASP-96 b), 2022: https://science.nasa.gov/missions/webb/nasas-webb-reveals-steamy-atmosphere-of-distant-planet-in-detail
9. Bell, Welbanks et al., *Methane throughout the atmosphere of the warm exoplanet WASP-80b*, Nature 2023: https://www.nature.com/articles/s41586-023-06687-0
10. NASA Science, *Habitable Worlds Observatory*: https://science.nasa.gov/astrophysics/programs/habitable-worlds-observatory/
11. NASA/JPL, *Autonomous Systems Help NASA's Perseverance Do More Science on Mars*: https://www.jpl.nasa.gov/news/autonomous-systems-help-nasas-perseverance-do-more-science-on-mars/ ; *NASA's Self-Driving Perseverance Mars Rover 'Takes the Wheel'*: https://www.jpl.nasa.gov/news/nasas-self-driving-perseverance-mars-rover-takes-the-wheel
12. NASA/JPL, *NASA Mars Rover Can Choose Laser Targets on Its Own*, 2016: https://www.jpl.nasa.gov/news/nasa-mars-rover-can-choose-laser-targets-on-its-own
13. R. N. Bracewell, *Communications from Superior Galactic Communities*, Nature 186, 670–671 (28. 5. 1960), doi:10.1038/186670a0; sken: https://lweb.cfa.harvard.edu/~loeb/Bracewell1960.pdf
14. [S] Wikipedia, *Bracewell probe*: https://en.wikipedia.org/wiki/Bracewell_probe (termín, rešerše hledání; Freitas & Valdes 1980 citováno z druhé ruky)
