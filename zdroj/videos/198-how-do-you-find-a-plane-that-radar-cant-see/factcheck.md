# Fact check — 198 How Do You Find a Plane That Radar Can't See?

Ověřováno proti `script 0.2.md`, 2026-12-10; číslování v0.3 shodné. **Od v0.4
(2026-12-10) je číslování podle `script 0.4.md`**: škrtnuta v0.3 S69, takže
v0.3 S70–S71 jsou teď S69–S70. Scény S01–S68 beze změny čísla.
Zdroje a jejich zkratky (Haulman, Zelko 2007, Dani/Kurir 2018, Vreme, AP 2005,
Tirpak 2001, Zikidis 2014, MIT LL, Rich 1994) jsou rozepsané v `reserse.md`,
tady se na ně jen odkazuje. Čísla jsou přepočítaná, ne opsaná.

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01 | 27. 3. 1999, „about twenty to nine in the evening“, F-117 nad Srbskem | Zelko 2007: *„19:40 Zulu, 20:40 local“* (už na padáku); Vreme 20:42. Wikipedie má 20:15 bez zdroje. Srbsko = součást SR Jugoslávie, místo pádu Buđanovci (Srem, Srbsko) | ✅ |
| S02 | letoun navržený tak, aby ho radar „barely notice“ | obecně; „barely“, ne „never“ — v souladu s pointou | ✅ |
| S03 | systém zavedený 1961 | S-125 zaveden do výzbroje 1961 (Wikipedie „S-125 Neva/Pechora“, infobox; Muzeum letectví Krakov: březen 1961; CIA: nasazování od 2. pol. 1961). Jednotka měla variantu **S-125M Neva-M** (1964, Vreme) — věta mluví o **systému**, ne o variantě | ✅ (v obraze psát „S-125“, ne „S-125M from 1961“) |
| S04 | dvě střely, zasáhla druhá | Haulman (*„fired two SAMs… only one hit“*); Zelko 2007 (první přeletěla, druhá zasáhla); Vreme (odstup 5 s) | ✅ |
| S05 | pilot se katapultoval, zachráněn do osmi hodin | Haulman (CSAR, MH-60 „Gator 07“) | ✅ |
| S08 | velitel baterie: *„There are no invisible aircraft. Only less visible ones.“* | AP 2005: *„I concluded that there are no invisible aircraft, but only less visible.“* — zkráceno, význam beze změny; je to anglický překlad AP, ne Daniho slova v originále | ✅ (citát mírně upraven, „but“ vypuštěno) |
| S10 | ozvěna slábne se čtvrtou mocninou vzdálenosti | radarová rovnice S/N ∝ σ/R⁴ (MIT LL, přednáška 2); tam i zpět, každá cesta 1/R² | ✅ |
| S12–S13 | ozvěna 10 000× slabší → vidět z desetiny vzdálenosti | R ∝ σ^¼; 10 000^¼ = **10** (spočítáno). MIT LL: dvojnásobný dosah = σ ×16 (16^¼ = 2) | ✅ **ilustrační poměr**, ne RCS F-117 |
| S14 | běžný letoun na 200 km → tento na 20 km | 200 / 10 = 20 (spočítáno). „ordinary jet“ a 200 km jsou zvolené pro příklad, ne údaj konkrétního radaru | ✅ |
| S15 | stealth není neviditelnost, kupuje vzdálenost | plyne z S10–S14; tak to říká i Dani (S08) | ✅ |
| S18 | tvar odráží vlnu jinými směry | Zikidis 2014, kap. 7: *„reflect the radar energy to irrelevant directions and not back to the emitting radar“* | ✅ |
| S19 | nátěry pohltí část zbytku | RAM, Zikidis 2014 | ✅ |
| S20 | oba triky fungují nejlíp proti vlnám o pár centimetrech | Zikidis 2014, kap. 10: *„designed… mainly in the X and Ku bands“*; X ≈ 2,5–3,75 cm, Ku ≈ 1,7–2,5 cm | ✅ |
| S21 | právě takové radary míří střely | naváděcí radary SAM v pásmu X; SNR-125 3 cm (reserse kap. 1) | ✅ |
| S22 | některé radary včasné výstrahy mají vlny kolem 2 m | P-18: 150–170 MHz → λ = c/f = 300/170…300/150 = **1,76–2,0 m** (spočítáno) | ✅ |
| S23 | „sklopené zrcadlo“ funguje, jen když je mnohem větší než vlna | optická oblast rozptylu λ ≪ a (MIT LL, přednáška 4) | ✅ zjednodušení |
| S24 | vlna 2 m ≈ velikost ocasních ploch | F-117 je celkem vysoký 3,78 m (USAF fact sheet / Milavia), ocasní plochy V tedy řádově 2–3 m. Zikidis 2014: vlna *„comparable with parts of the aircraft, e.g., the stabilators or the wings“* | ✅ řádově |
| S24 | plochy „rezonují“ a rozptylují do všech směrů, i zpět k radaru | rezonanční (Mie) oblast; Zikidis 2014: RCS v nižších pásmech *„up to 10 times higher or even more“* | ✅ zjednodušení (anténa = obraz, ne tvrzení) |
| S25 | klasický absorbér tloušťky ~λ/4 → na 2 m vlnu půl metru | Salisburyho stínítko λ/4 (Knott, Shaeffer, Tuley, *Radar Cross Section*); 2 m / 4 = **0,5 m** (spočítáno). Moderní RAM jsou tenčí, ale v nízkých pásmech málo účinné (Zikidis 2014; Kopp) — proto „a classic absorber“ | ✅ |
| S27 | ostrý obraz chce anténu mnoho vlnových délek širokou | šířka svazku ≈ λ/D | ✅ |
| S28 | běžný dlouhovlnný radar: svazek 6°, na 25 km přes 2,5 km | P-18 svazek 6° (radartutorial). 2 × 25 km × tan 3° = **2,62 km** (spočítáno) | ✅ |
| S29–S30 | dlouhé vlny najdou, střelu nenavedou | Kopp: metrové radary sloužily k navedení X-band radarů; Quwa o JY-27A: *„generally not able to guide a missile“*; P-18 rozlišení 900 m | ✅ |
| S32 | podplukovník Zoltán Dani; P-18 (2 m) a naváděcí radar (3 cm) | Vreme, Haulman; P-18 a SNR-125 reserse kap. 1 | ✅ |
| S33 | posádka počítala, že nad 10 s přiletí protiradarová střela | Muminović (Vreme): *„sve preko deset sekundi skoro sigurno privuče antiradarsku raketu“* | ✅ |
| S34 | 4–5 slabých odrazů na asi 25 km | Dani/Kurir 2018 | ✅ |
| S35 | naváděcí radar zapnutý na pár sekund, jen do směru od P-18 | Muminović: 5, 10, 12 s; Dani: první hledání 5–6 s | ✅ |
| S36 | 1. a 2. hledání nic, 3. ano, 13 km | Dani/Kurir 2018 (*„Azimut 235° i daljina 13“*, třetí hledání); Vreme (13 km) | ✅ |
| S37 | dvě střely pár sekund po sobě | Vreme (5 s), Dani | ✅ |
| S38 | léta se tvrdilo, že radar tajně upravil; sám to řekl 2005 | AP 2005 („upravila“, „elektromagnetické vlny“); Haulman to přebírá | ✅ |
| S39 | 2018 řekl opak: žádná úprava, běžný kmitočet stačil | Dani/Kurir 2018: *„frekvencija… bila sasvim dovoljna“*, *„nije bilo nikakve modifikacije“* | ✅ |
| S40 | ten večer F-117 letěly bez obvyklého doprovodu rušicích letounů | BBC 2012 (podle Zelka), Zelko 2007, TWZ 2020. **Důvod (počasí vs. přesměrování) je sporný — ve scénáři záměrně neuveden** | ✅ |
| S41 | cíl na 13 km, přesuny baterie | Vreme: 22 pozic za válku | ✅ |
| S43–S45 | stealth vlnu neodrazí zpět, přijímač jinde ji chytí; bistatický / multistatický radar | Zikidis 2014, kap. 7 | ✅ |
| S48–S49 | letadlo mezi vysílačem a přijímačem vrhá rádiový stín, závisí jen na obrysu, ne na tvaru a nátěru | dopředný rozptyl, Babinet: σ ≈ 4πA²/λ², A = plocha siluety (El-Darymli & Gierull, arXiv 2609.09390; Glaser 1985; Willis 2005) | ✅ |
| S50 | funguje jen v úzkém pásu mezi stanicemi, nepozná přesně polohu („tripwire“) | úzký lalok ~λ/rozměr; na spojnici špatně měří vzdálenost i Doppler (reserse kap. 7); ruský Barrier-E = „radarový plot“ | ✅ |
| S52–S53 | FM, TV, mobilní sítě; přijímač zná původní vysílání a z odrazů určí polohu | pasivní koherentní lokace (Silent Sentry, TwInvis; Zikidis 2014, kap. 8) | ✅ |
| S54 | pasivní radar je bistatický; **FM a TV** vysílají na vlnách mnohem delších než naváděcí radary; nedává cíl pro protiradarovou střelu | FM 88–108 MHz → λ ≈ **2,8–3,4 m**; TV VHF 174–230 MHz → 1,3–1,7 m, UHF 470–790 MHz → **0,38–0,64 m**; naváděcí radar S-125 ~3 cm (spočítáno). Silent Sentry: pasivní, nepřitahuje ARM | ✅ v0.4. **v0.3 tvrdila „broadcasts“ obecně a S52 přitom jmenuje mobilní sítě**: 5G n78 (3,5 GHz) = 8,6 cm, jen ~3× delší, a 5G mmWave (26 GHz) = 1,15 cm, tedy **kratší** než 3 cm. Proto zúženo na FM a TV |
| S55 | 2018 německá firma tvrdila, že pasivním radarem sledovala dva F-35 při odletu z aerosalonu v Berlíně | Hensoldt TwInvis, ILA 2018, Defense News 30. 9. 2019 | ✅ (tvrzení firmy, ve scénáři jako „said“) |
| S56 | Lockheed odpověděl: radarové odražeče a zapnuté transpondéry | Defense News 2019 (Luneburgovy čočky); „so that they'd be seen“ = účel odražečů při letu v civilním prostoru | ✅ |
| S57 | veřejně nebylo prokázáno sledování stealth letadla na skutečné misi pasivním radarem | reserse kap. 8; TWZ 2019 | ✅ |
| S59–S60 | letadla vysílají (rádio, datalink, IFF, radar); z rozdílu časů příchodu na několika stanicích se určí poloha | TDOA multilaterace — Tamara, VERA (ERA, MO ČR) | ✅ |
| S61 | Tamara a pak VERA z Pardubic | Tesla Pardubice (Tamara), ERA a.s. Pardubice (VERA) | ✅ |
| S62 | 2004 česká vláda po tlaku Washingtonu zablokovala prodej VERA do Číny; USA pak jednu koupily k testům | Jamestown *China Brief* 2005 (ČTK, JDW); Powell × Svoboda; převzetí v Pardubicích 8/2005 (ČTK) | ✅ (rok 2004 sedí; měsíc sporný, ve scénáři není) |
| S63 | léta se šířila fáma, že Tamara pomohla sestřelit F-117 | Reuters 1. 4. 1999 (titulek), The Register 2004 | ✅ |
| S64 | nemohla: F-117 neměl radar a na misi jinak mlčel | Zikidis 2014: *„the F-117A carried no radar at all“*; pasivní ESM potřebuje vysílání cíle | ✅ („kept everything else as quiet as it could“ = emisní disciplína; ne že by nevysílal nic) |
| S68–S69 | většina metod řekne „něco tam je“, ne dost přesně pro zásah; „that night over Serbia, 13 km was near enough“ | shrnutí S29–S57; 13 km Dani/Vreme; Srbsko viz S01 | ✅ |
| S70 | otázka do komentářů | názor, nic k ověření | — |

## Vynecháno záměrně (kdyby se divák ptal)

- **Otevřené pumovnice** — sporné, spíš nepravděpodobné (bomby už shozené,
  kurz od cíle). Fyzika by seděla (pravý úhel dvířek, Rich 1994). Reserse kap. 2.
- **Čísla RCS konkrétních letadel** — veřejně jen odhady z druhé ruky
  (Zikidis 2014 tab. 1 stojí na globalsecurity a fóru). Reserse kap. 6.
- **Druhý zasažený F-117** (Hainline, TWZ 2020) — zásah doložen, datum sporné.
- **Infračervené vyhledávání** — škrtnuto v v0.2 (zpětná vazba), doloženo v reserse kap. 9.
- **„Lucky shot“ / „good shot“ a „more predictable than we should have been“** —
  škrtnuto v v0.2; citáty doložené (Tirpak 2001, Zelko 2007).
