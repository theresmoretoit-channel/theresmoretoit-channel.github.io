# 202 — fact check (scénář v0.3)

Ověřeno 2026-12-13. Podklad: `research.md` (rešerše, brána jako tvrzení,
ne jako doklad) a nový průchod zdroji. **Co jsem četl v originále:**
Sellner a kol., New J. Phys. 19, 083023 (2017) (článek na iopscience,
přes WebFetch: abstrakt, část 2.1 a odstavec s mezemi tlaku), BASE —
přednáška PBC 6. 4. 2022 na Indico (celé PDF, vzorce pro hustotu z doby
držení), Smorra a kol., arXiv:2308.12873 (BASE, kryogenní okénko),
PDG 2024 *Astrophysical Constants* (celé PDF) a PDG 2024 *Neutrinos in
Cosmology* (celé PDF), Lamb & Retherford, Phys. Rev. 72, 241 (1947)
(kopie umd.edu, celé PDF), ATLAS, arXiv:1904.03536 = PRL 123, 052001
(abstrakt), Lee a kol., arXiv:2606.20036 (abstraktová stránka),
Wikipedia *Sugar cube* (rozměry kostky).

**Nečetl jsem v originále:** Ferrière 2001 (hustoty mezihvězdného prostoru,
přebráno z `research.md`), Physics Today o Betheho výpočtu ve vlaku,
stránku Nobelovy ceny 1955, Hobson, Efstathiou & Lasenby 2006 (citát
„worst theoretical prediction“), Martin 2012, Van Waerbeke & Zhitnitsky
(PRD 2026), Gabrielse 1990 (mez 5×10⁻¹⁷ Torr znám jen z Gabrielseho přehledu
2006 přes výňatek), tiskovou zprávu CERN *BASE antiprotons celebrate their
first birthday* (odkaz je mrtvý, citát „less than three matter particles
per cubic centimetre“ mám jen z výňatku vyhledávače).

**Hlavní nález: cukrová kostka není centimetr krychlový.** Typická kostka
má 16 × 16 × 11 mm až 20 × 20 × 12 mm (Wikipedia *Sugar cube*), tedy
**2,8 až 4,8 cm³**. Všechna čísla „na cukrovou kostku“ ve scénáři jsou
přitom hodnoty **na 1 cm³**, takže jsou 3–5× podhodnocená. Týká se to
sedmi scén (S02, S11, S15, S17, S19, S22, S24) a je to jediný důvod
jejich ❌ — čísla na cm³ jinak sedí. Oprava je níž ve dvou variantách.

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01 | vezmi krabici, vyprázdni ji i se vzduchem | řečnický úvod | ✅ rétorika |
| S02 | prostor velikosti cukrové kostky obsahuje ~25 miliard miliard molekul vzduchu | n = p/kT: 101 325 Pa / (k · 288,15 K) = **2,55×10¹⁹ /cm³** (při 20 °C 2,50×10¹⁹). Číslo platí pro **1 cm³**; kostka má 2,8–4,8 cm³ → 0,7–1,2×10²⁰ | ❌ objem kostky (číslo na cm³ ✅) |
| S03 | když je odstraníš, zdá se krabice prázdná | rétorika | ✅ rétorika |
| S04 | ani nejlepší vakuum není prázdné, je plné věcí, které žádná pumpa neodstraní | tepelné fotony stěn (S15–S17), reliktní neutrina (S22), temná hmota (S24) — všechny doložené níž | ✅ |
| S05 | co je v prázdném prostoru a proč něco z toho rozpíná vesmír | otázka; „seem to be pushing“ je opatrné, odpovídá S42–S48 | ✅ rétorika |
| S06 | po staletí mnozí tvrdili, že skutečné prázdno nemůže existovat; Aristotelés byl jeden z nich | Aristotelés, *Fyzika* IV, 6–9 argumentuje proti prázdnu (`research.md` §1, Grant 1981). „Many“, ne „all“ — atomisté prázdno připouštěli, sedí | ✅ |
| S07 | ve 40. letech 17. stol. Torricelli naplnil trubici rtutí a obrátil ji; rtuť klesla a nahoře nechala mezeru, do které nic nevpustili | Torricelliho dopis Riccimu 11. 6. 1644, pokus 1643/44 (`research.md` §1). Mezera ale **není prázdná**: rtuťové páry ~0,17 Pa při 20 °C → 0,17 / (k · 293 K) = **4×10¹³ atomů/cm³**. Věta „nothing had been let into“ je doslova pravdivá (nic se dovnitř nedostalo zvenčí, páry jsou z rtuti samé) a prázdnotu netvrdí. Drobnost: první provedení se někdy připisuje Vivianimu podle Torricelliho návrhu; Torricelli v dopise píše „we have made“ | ✅ s výhradou (bez nutné opravy; obraz nesmí mezeru popsat jako „perfect vacuum“) |
| S08 | **nejprázdnější prostor kdy změřený na Zemi** je v malé pasti v CERN, chlazené na ~6 K | Sellner 2017: „The traps are placed inside an indium-sealed copper cylinder with a volume of 1.2 l and cooled to about 6.2 K.“ ✅ teplota i „small“. **Rekord neprokázán:** článek sám rekord v tlaku netvrdí (jen „antimatter trapping for such a long time period has never been reported before“). Přednáška BASE 2022 mluví o „our record“ a „the lowest, measureable pressure“ — ale jde o **pozdější** běh 2018/19 (p_H < 0,46×10⁻¹⁸ mbar), ne o výsledek 2017, a je to tvrzení týmu o sobě. Konkurent, kterého jsem našel: Gabrielse 1990, < 5×10⁻¹⁷ Torr při 4,2 K → **~115 /cm³** (spočteno), tedy horší. Nezávislý zdroj, který by BASE označil za světový rekord, jsem nenašel. A „measured“ je nepřesné: hustota je **horní mez odvozená** z toho, že antiprotony nemizí, ne údaj měrky | ✅ s výhradou → **opravit** (viz níž) |
| S09 | drží antiprotony, antihmotu; při dotyku s běžným atomem zaniknou oba | antiproton anihiluje s nukleonem atomu, atom (molekula) tím zanikne | ✅ |
| S10 | 2017 tým oznámil, že tam antiprotony držel přes rok; to funguje jen když tam skoro nic jiného není | Sellner (NJP, srpen 2017): „Continuous monitoring of a cloud of antiprotons stored in a Penning trap for 405 days“; „Within the entire observation time we have not observed any antiproton decay or annihilation with residual gas.“ Úbytky z 18 na 1 antiproton byly **záměrné odběry** pro sousední pasti, ne anihilace | ✅ |
| S11 | z toho spočítali horní mez zbylého plynu: méně než dvě molekuly v prostoru cukrové kostky | **Odvozeno z doby držení — ano.** Sellner: „Based on this result we can derive upper limits of the partial pressures of hydrogen and helium“, p_H < 1,2×10⁻¹⁸ mbar, p_He < 2,7×10⁻¹⁸ mbar (68 % CL). BASE 2022: n [cm⁻³] = 3,72×10⁸ / τ[s] (z účinného průřezu záchytu antiprotonu vodíkem). Spočteno: τ = 10,2 roku = 3,22×10⁸ s → **n_H < 1,2 /cm³**; přes tlak při 6,2 K 1,4 /cm³. **Helium:** p_He při 6,2 K → 3,2 /cm³, podle vzorce BASE 2,6 /cm³. Mluvčí BASE (CERN 2017, jen z výňatku): „less than three matter particles left per cubic centimetre“. Tedy „fewer than two“ platí **jen pro vodík**; pro „the gas“ celkem je poctivé „fewer than three“. A **na cukrovou kostku** (3–5 cm³) vychází < 4–6 molekul vodíku, < 8–13 atomů helia | ❌ objem kostky + výhrada „dvě“ jen pro vodík |
| S12 | to je zhruba tak prázdné jako prostor mezi hvězdami; z 25 miliard miliard na jednu nebo dvě | Ferrière 2001 (z `research.md`): teplá fáze 0,2–0,5 /cm³, studená neutrální 20–50, horká 0,0065, molekulová mračna 10²–10⁶; běžně citovaný průměr v disku ~1 /cm³. 1–3 /cm³ je „roughly“ ✅. „One or two“ je horní mez, ne naměřená hodnota (může být i méně), a s heliem spíš „two or three“ | ✅ s výhradou (navázat na opravu S11) |
| S13 | stěny svítí | každé těleso s T > 0 vyzařuje tepelně | ✅ |
| S14 | vše s teplotou vydává světlo, většinu oko nevidí | tepelné záření; při pokojové teplotě vrchol ~10 µm (infračervené), při 6,2 K Wien λ_max = 2,898 mm·K / 6,2 K = **0,47 mm** (submilimetrové) | ✅ („light“ ve smyslu elektromagnetického záření) |
| S15 | i stěny při 6 K plní krabici; skoro pět tisíc fotonů v každé cukrové kostce | PDG: n_γ = 410,73 (T / 2,7255 K)³ cm⁻³ → 6,2 K: **4 835 /cm³** (6,0 K: 4 382). Na cm³ ✅; na kostku 3–5 cm³ → **14 000–23 000** | ❌ objem kostky (číslo na cm³ ✅) |
| S16 | tisíce fotonů na každou molekulu; nedají se vyčerpat; dokud mají stěny teplotu, vydávají další | 4 835 / 1,4 = **3 450** (vodík); s heliovou mezí 4 835 / 3,2 = **1 500**. Je to **dolní mez** poměru (molekul může být méně). Rovnovážné záření dutiny: stěny fotony pohlcují a vyzařují, čerpat se nedá | ✅ (když S11 přejde na „three“, „thousands“ → „over a thousand“, viz opravy) |
| S17 | jen ochladit stěny; při pokojové teplotě ~500 milionů fotonů v každé kostce | 293 K: **5,1×10⁸ /cm³**, 300 K: 5,5×10⁸. Na cm³ ✅; na kostku **1,5–2,6×10⁹** | ❌ objem kostky (číslo na cm³ ✅) |
| S18 | ve vesmíru stěny nejsou, ale obloha slabě svítí v mikrovlnách, zbytek světla raného vesmíru | reliktní záření, T = 2,7255 K (PDG), vypuštěné ~372 000 let po velkém třesku (PDG t* = 371,8 kyr) | ✅ |
| S19 | kosmické mikrovlnné pozadí: ~400 fotonů v každé kostce, kamkoli jdeš | PDG: **410,73 /cm³**. Na cm³ ✅; na kostku **1 200–2 000**. „Anywhere“ — záření je izotropní a vyplňuje celý vesmír ✅ | ❌ objem kostky (číslo na cm³ ✅) |
| S20 | v laboratoři to jde překonat: kov nepustí záření oblohy dovnitř; při 0,01 K klesne záření uvnitř na ~1 foton v 50 litrech | Spočteno: 410,73 × (0,01/2,7255)³ = **2,03×10⁻⁵ /cm³ → 1 foton na 49 l** ✅. Kov mikrovlny odstíní (hloubka vniku v mědi u stovek GHz zlomky µm) ✅. Rozpouštěcí kryostaty dosahují pod 10 mK běžně (supravodivé qubity; obecně známé, výrobce v tomto průchodu neotevřen). **Výhrady:** (1) je to **rovnovážný výpočet**, ne měření — u 10 mK je tepelná vlnová délka ~0,3 m (Wien 0,29 m), takže v krabici menší než desítky cm neplatí spojitý vzorec a fotonů je **ještě méně**; (2) ve skutečných aparaturách prosakuje záření z teplejších stupňů a efektivní teplota bývá vyšší. „If you cool them“ je podmíněné, takže věta drží | ✅ s výhradou (bez nutné opravy) |
| S21 | raný vesmír zanechal i neutrina, drobné částice, které skoro s ničím neinteragují | PDG *Neutrinos in Cosmology*: „A relic neutrino background pervading the Universe … is a generic prediction of the standard hot Big Bang model“ | ✅ |
| S22 | ~340 v každé kostce; projdou stěnami, Zemí i tebou | PDG: „the total neutrino average number density today: n⁰_ν = 339.5 cm⁻³“; přepočet (9/11)·n_γ = **336 /cm³** (3 druhy ν + ν̄). Na cm³ ✅; na kostku **950–1 600**. Průchod stěnou: účinný průřez reliktních neutrin je zanedbatelný ✅ | ❌ objem kostky (číslo na cm³ ✅) |
| S23 | přímo je zatím nikdo nezachytil; měření raného vesmíru říkají, že tam mají být | PDG: „While it has not yet been detected directly, it has been indirectly confirmed by the accurate agreement of predictions and observations of: a) the primordial abundance of light elements … b) the power spectrum of Cosmic Microwave Background“; „N_eff significantly different from zero (at more than 15σ) and consistent with the expected number 3.044 yields a powerful indirect confirmation“; Planck+BAO N_eff = 2,99 ± 0,17. Přímá detekce se teprve plánuje (PTOLEMY) | ✅ („measurements“ je přesné, zamítnutí „physics tells us“ ve v0.2 bylo správně) |
| S24 | temná hmota u Slunce ~třetina hmotnosti protonu v každé kostce, plus minus faktor 2–3 | PDG: „local dark matter density ρχ: canonical value 0.3 GeV/c² cm⁻³ within factor 2–3“. 0,3 / 0,938 = **0,32 m_p na cm³** ✅. Na kostku **0,9–1,5 m_p** | ❌ objem kostky (číslo i nejistota na cm³ ✅) |
| S25 | ať je čímkoli, projde stěnami; žádná krabice na Zemi bez ní není, ani v principu | temná hmota se projevuje jen gravitačně; přímé detekce dávají jen horní meze účinného průřezu s běžnou hmotou. „Not even in principle“ je silné, ale gravitaci odstínit nejde | ✅ |
| S26 | odečti světlo, neutrina, temnou hmotu; co zbude? | rétorika | ✅ rétorika |
| S27 | podle fyziky ne nic; zbudou pole | standardní výklad kvantové teorie pole | ✅ |
| S28 | částice jsou vlnky v polích, která vyplňují prostor; foton v elektromagnetickém, elektron v elektronovém poli | standardní popularizace QFT (částice = kvantované excitace pole) | ✅ |
| S29 | bez vlnek pole zůstanou v nejklidnějším stavu; to je vakuum | vakuum = základní stav (nejnižší energie) polí | ✅ |
| S30 | ani v nejnižším stavu pole nejsou úplně klidná; kvantová fyzika to nedovolí; zůstává chvění | nulové kmity: střední hodnota pole ve vakuu je 0, ale rozptyl měření nenulový (relace neurčitosti). „Jitter“ je obraz rozptylu, ne pohybu v čase (vakuum je stacionární stav) | ✅ (popularizace, opraveno už ve v0.3) |
| S31 | „particles popping in and out“ je obraz matematiky, nikdo to neviděl | Strassler, Jaffe 2005 (`research.md` §4): virtuální částice jsou členy výpočtu, ne pozorované objekty | ✅ |
| S32 | lidé viděli účinky; první přišel jako překvapení | Lambův posun je obvykle uváděn jako první jasný doklad. Ale Lamb sám píše, že výsledek je „in essential agreement with Pasternack's hypothesis“ — Pasternack 1938 navrhl posun hladiny S už z nejasných spektroskopických měření (Houston 1937, Williams 1938). „Surprise“ vůči teorii sedí, „the first one“ je trochu ostré | ✅ s výhradou (volitelná oprava „first clear one“) |
| S33 | 1947 Lamb a Retherford změřili dvě energetické hladiny vodíku; teorie říkala, že mají být přesně stejné | Lamb & Retherford 1947: „According to the Dirac theory, this state [2²S½] exactly coincides in energy with the 2²P½“ | ✅ |
| S34 | nebyly; rozdíl ~3 desetimiliontiny energie, která drží atom pohromadě; napsali „contrary to theory“ | Lamb 1947: „contrary to theory … the 2²S½ state is higher than the 2²P½ by about 1000 Mc/sec“ ✅ doslovně. Spočteno: h · 1000 MHz = **4,14×10⁻⁶ eV**; / 13,606 eV = **3,0×10⁻⁷** ✅ (dnešní 1 057,8 MHz → 3,2×10⁻⁷). Pozn.: 13,6 eV je ionizační energie **základního** stavu; vůči vazbě hladiny n = 2 (3,4 eV) by to bylo 1,2×10⁻⁶. „The energy holding the atom together“ = ionizační energie vodíku, obhajitelné | ✅ |
| S35 | Bethe o tom slyšel na konferenci a vysvětlení spočítal ve vlaku cestou zpět; elektron sedí v chvějících se polích a ta do něj šťouchají | Shelter Island 2.–4. 6. 1947; „On the train he finished a calculation of the Lamb shift … 1040 megahertz“ (Physics Today, přes `research.md`, S). Bethe počítal **vlastní energii elektronu** (vyzařování a pohlcování virtuálních fotonů, s renormalizací hmotnosti), ne doslova „šťouchání“. Obraz „elektron třesený nulovými kmity pole“ je Weltonův výklad (1948) téhož jevu, kvalitativně správný (rozmazání polohy elektronu zvedne hladinu S, která má hustotu u jádra); Lamoreaux 2007: Lamb shift „could be understood as the interaction of a hydrogen atom with the zero-point fluctuations of the electromagnetic field“ | ✅ s výhradou (přijatelná popularizace, bez nutné opravy) |
| S36 | jeho číslo se trefilo na pár procent; Lamb za to dostal Nobelovu cenu 1955 | 1040 vs 1000 MHz = **4 %** (vůči dnešním 1 057,8 MHz 1,7 %) ✅. Nobel 1955 Lamb „for his discoveries concerning the fine structure of the hydrogen spectrum“ (spolu s Kuschem; nobelprize.org přes `research.md`) ✅. Retherford cenu nedostal, scénář to netvrdí | ✅ |
| S37 | dva paprsky světla by měly projít jeden druhým; v klasické fyzice vždy | Maxwellovy rovnice jsou lineární → superpozice, žádný rozptyl | ✅ |
| S38 | když prostor mezi nimi není úplně prázdný, světlo se může, velmi vzácně, odrazit od světla | rozptyl γγ → γγ přes smyčku virtuálních nabitých částic (Euler–Heisenberg) | ✅ |
| S39 | 2019 ATLAS v CERN ohlásil pozorování přesně toho; rozptyl světla na světle ve vakuu | arXiv:1904.03536 = PRL 123, 052001: „observation of the light-by-light scattering process, γγ→γγ, in Pb+Pb collisions at √s_NN = 5.02 TeV“, 59 kandidátů proti pozadí 12 ± 3, **8,2σ** ✅. **Ale nebyly to „dva paprsky“**: šlo o ultraperiferní srážky olověných jader, kvazireálné fotony z elektromagnetických polí jader, která se minula. „Exactly that“ hned po „two beams of light“ (S37) to tvrdí. „In a vacuum“ obhajitelné (jádra se nesrazí, interakce je mezi poli v prázdné trubici) | ✅ s výhradou → **opravit** (viz níž) |
| S40 | prázdný prostor se chová trochu jako materiál, velmi tenký, ale skutečný | polarizace vakua; Eulerova–Heisenbergova efektivní teorie dělá z vakua nelineární optické prostředí (v silných polích dvojlom). Bez polí má vakuum index lomu přesně 1 — „a bit like“ a „very thin“ to unesou | ✅ (metafora) |
| S41 | nesou pole bez obsahu energii a váží ta energie něco? | otázka | ✅ rétorika |
| S42 | koncem 90. let dva týmy na vzdálených explodujících hvězdách zjistily, co nikdo nečekal: rozpínání se nezpomaluje, zrychluje | Riess a kol. 1998, Perlmutter a kol. 1999, supernovy Ia; Nobel 2011 „for the discovery of the accelerating expansion of the Universe through observations of distant supernovae“ (`research.md` §5). „Nobody expected“ — oba týmy měřily zpomalení; několik teoretiků Λ předtím navrhovalo, ale jako obecné očekávání sedí | ✅ |
| S43 | něco ho rozpíná; jmenuje se temná energie a tvoří ~70 % veškeré energie vesmíru | PDG / Planck 2018: Ω_Λ = **0,685 ± 0,007** | ✅ |
| S44 | nejjednodušší vysvětlení: energie prázdného prostoru, každý m³ nese stejné malé množství | kosmologická konstanta ≡ energie vakua se stálou hustotou; nejjednodušší model (ΛCDM) | ✅ |
| S45 | převedeno na hmotnost ~3,5 protonu na m³ | PDG: ρ_Λ = 5,83×10⁻³⁰ g/cm³ = 5,83×10⁻²⁷ kg/m³; / 1,6726×10⁻²⁷ kg = **3,49 protonu/m³**. Kontrola přes ρ_crit (H₀ = 67,4): 8,53×10⁻²⁷ × 0,685 = 5,85×10⁻²⁷ ✅ | ✅ |
| S46 | kus vesmíru velikosti Země: atomy ~0,5 mg, temná hmota ~2,5 mg | V_Země = 1,083×10²¹ m³; ρ_crit/h² = 1,878×10⁻²⁶ kg/m³. Baryony Ω_b h² = 0,02237 → 4,20×10⁻²⁸ kg/m³ → **0,46 mg**; temná hmota Ω_c h² = 0,1200 → 2,25×10⁻²⁷ → **2,44 mg** ✅. „Atoms“ = běžná (baryonová) hmota, většina je ionizovaný plyn mezi galaxiemi, ne atomy — běžná zkratka (NASA „atoms 5 %“) | ✅ |
| S47 | temná energie odpovídá ~6 mg; není to látka, kterou lze zvážit, ale energie počítaná jako hmotnost | 5,85×10⁻²⁷ × 1,083×10²¹ = **6,33 mg** ✅ („about six“); E = mc² | ✅ |
| S48 | vede, protože nikdy neřídne; hmota se s růstem vesmíru ředí, každý nový m³ má svůj podíl temné energie | platí pro kosmologickou konstantu (w = −1), na kterou scénář navázal v S44; měřené w ≈ −1 v rámci nejistot. Signál DESI (2,8–4σ podle volby dat, po rekalibraci supernov slabší; `research.md` §6) naznačuje, že se může pomalu měnit — „never“ je tedy tvrzení modelu, ne měření | ✅ s výhradou (volitelné změkčení) |
| S49 | když fyzici sečtou, co mají známá pole přispět k energii vakua, vyjde příliš mnoho | standardní formulace problému kosmologické konstanty (Weinberg 1989, Martin 2012) | ✅ |
| S50 | některé odhady dávají Higgsův podíl ~10⁵⁵× víc, než se měří; hrubší 10¹²⁰ | ρ_Λ = 5,83×10⁻²⁷ kg/m³ · c² → přes (ħc)³ = **2,51×10⁻⁴⁷ GeV⁴** = (2,24 meV)⁴. Higgsův potenciál v minimu m_H² v² / 8 = 125,25² × 246,22² / 8 = **1,19×10⁸ GeV⁴** → poměr **4,7×10⁵⁴ ≈ 10⁵⁵** ✅ (Martin 2012: renormalizovaná nulová energie ≃ −1,2×10⁸ GeV⁴ ≃ −10⁵⁵ ρ_crit). Planckovo useknutí: redukovaná M_Pl⁴ → **10¹²⁰**, plná M_Pl⁴ → 10¹²³, s faktorem 1/16π² → 10¹¹⁸ ✅ („cruder“ sedí) | ✅ |
| S51 | občas se tomu říká nejhorší předpověď ve fyzice; to je trochu nespravedlivé, teorie vlastně číslo nepředpovídá | Hobson, Efstathiou & Lasenby 2006: „probably the worst theoretical prediction in the history of physics“ (jen sekundárně). V QFT je absolutní energie vakua renormalizovaný parametr, který teorie neurčuje; problém je jemné ladění, ne neúspěšná předpověď (Martin 2012; hájí to řada autorů) | ✅ |
| S52 | ty obrovské příspěvky se nějak vyruší skoro dokonale, zbude malý zbytek, nikdo neví proč | standardní „fine-tuning“ formulace (Weinberg 1989). Výhrada: věta podává vyrušení jako fakt; přesněji „musely by se vyrušit“ — za předpokladu, že ty příspěvky gravitují (existují návrhy, kde energie vakua negravituje). S S51 („teorie číslo nepředpovídá“) je kondicionál konzistentnější | ✅ s výhradou (volitelná oprava) |
| S53 | jeden návrh: silná interakce, ta co drží kvarky pohromadě, by za tím mohla být; je to jen návrh, důkazy nejsou rozhodující | Lee, van de Bruck, Di Valentino, Van Waerbeke, Zhitnitsky, arXiv:2606.20036, ApJ 1012, 172 (2026): energie temné energie „emerges as a global vacuum response to an expanding spacetime“ z QCD; Van Waerbeke & Zhitnitsky, PRD 2026. Silná interakce váže kvarky ✅. ln B ≈ 2 je podle Trotty „weak evidence“ (`research.md` §0) → „isn't decisive“ ✅. **Riziko:** „behind it“ hned po S52 („nobody knows why [they cancel]“) se čte jako „silná interakce vysvětluje to vyrušení“. Návrh ale vyrušení **nevysvětluje** — definuje temnou energii jako rozdíl proti plochému prostoru, tedy velkou energii vakua předpokládá negravitující (`research.md` §0) | ✅ s výhradou → **opravit** „it“ |
| S54 | shrnutí: světlo, které žádná pumpa neodstraní; neutrina a temná hmota procházející stěnami; pole, která nikdy úplně neutichnou, s energií, která možná rozpíná vesmír | shrnuje S15–S48; „may be“ ✅ | ✅ |
| S55 | prázdný prostor není nic; je to, co zbude, když je pryč vše odstranitelné | pointa | ✅ rétorika |
| S56 | otázka do komentářů | otázka | ✅ rétorika |

**Souhrn:** ✅ 39 · ✅ s výhradou 10 (S07, S08, S12, S20, S32, S35, S39,
S48, S52, S53) · ❌ 7 (S02, S11, S15, S17, S19, S22, S24 — všechny
z jediné příčiny, objemu cukrové kostky).

## Výpočty

Konstanty CODATA (k = 1,380649×10⁻²³ J/K, h = 6,62607015×10⁻³⁴ J·s),
PDG 2024 (n_γ, ρ_Λ, Ω_b h², Ω_c h², h = 0,674, ρ_crit = 1,87834×10⁻²⁶ h² kg/m³).

| veličina | výpočet | výsledek |
|---|---|---|
| vzduch u moře | 101 325 / (k · 288,15) | 2,55×10¹⁹ /cm³ |
| BASE 2017, vodík | 3,72×10⁸ / (10,2 a = 3,22×10⁸ s); přes tlak 1,2×10⁻¹⁸ mbar při 6,2 K | < 1,2; < 1,4 /cm³ |
| BASE 2017, helium | 2,7×10⁻¹⁸ mbar při 6,2 K; vzorec BASE × 2,26 | < 3,2; < 2,6 /cm³ |
| BASE 2018/19 (přednáška, nepublikováno v článku) | 0,46 / 1,04×10⁻¹⁸ mbar při 6,2 K | H < 0,54, He < 1,2 /cm³ |
| Gabrielse 1990 | 5×10⁻¹⁷ Torr = 6,7×10⁻¹⁵ Pa při 4,2 K | ~115 /cm³ |
| tepelné fotony | 410,73 · (T / 2,7255 K)³ | 6,2 K: 4 835; 293 K: 5,1×10⁸; 300 K: 5,5×10⁸; 0,01 K: 2,03×10⁻⁵ /cm³ = 1 / 49 l |
| reliktní neutrina | (9/11) · 410,73; PDG s korekcemi | 336; 339,5 /cm³ |
| temná hmota u Slunce | 0,3 GeV / 0,938 GeV | 0,32 m_p /cm³ |
| Lambův posun | h · 10⁹ Hz = 4,14×10⁻⁶ eV; / 13,606 eV | 3,0×10⁻⁷ |
| temná energie | 5,83×10⁻²⁷ kg/m³ / m_p | 3,49 p/m³; v objemu Země 6,3 mg |
| atomy, temná hmota v objemu Země | Ω h² · 1,878×10⁻²⁶ · 1,083×10²¹ m³ | 0,46 mg; 2,44 mg |
| ρ_Λ v GeV⁴ | 5,83×10⁻²⁷ · c² / e · (ħc)³ | 2,51×10⁻⁴⁷ GeV⁴ |
| Higgs / pozorované | (m_H² v² / 8) / ρ_Λ | 4,7×10⁵⁴ |
| Planck / pozorované | M̄_Pl⁴ / ρ_Λ; M_Pl⁴ / ρ_Λ | 10¹²⁰; 10¹²³ |

## Navržené opravy scénáře

### 1. Cukrová kostka (S02, S11, S15, S17, S19, S22, S24) — ❌, nutné

Kostka má 2,8–4,8 cm³, čísla jsou na 1 cm³. Dvě cesty, rozhoduje uživatel.

**Varianta A (doporučuju): jednotka „cubic centimetre“, kostka jen
jednou pro představu.** Čísla zůstanou přesná a beze změny. Stojí to
~3 slabiky navíc na výskyt, celkem odhadem +5 s.

- **S02** *A space the size of a sugar cube / holds about twenty-five billion billion / molecules of air.* →
  ```
  A single cubic centimetre,
  smaller than a sugar cube,
  holds about twenty-five billion billion
  molecules of air.
  ```
- **S11** *fewer than two molecules / in a space the size of a sugar cube.* →
  ```
  fewer than three atoms or molecules
  in every cubic centimetre.
  ```
  (zároveň řeší, že „dvě“ platí jen pro vodík, viz bod 2)
- **S15** *photons, in every sugar cube of space.* → *photons, in every cubic centimetre.*
- **S17** *in every sugar cube.* → *in every cubic centimetre.*
- **S19** *into every sugar cube of space.* → *into every cubic centimetre of space.*
- **S22** *in every sugar cube of space.* → *in every cubic centimetre of space.*
- **S24** *in every sugar cube,* → *in every cubic centimetre,*

**Varianta B: nechat kostku a přepočítat na ~4 cm³** (kostka 16 mm).
Čísla jsou pak jen tak přesná jako „velikost kostky“ (±30 %):

| scéna | teď | na kostku ~4 cm³ |
|---|---|---|
| S02 | twenty-five billion billion | **about a hundred billion billion** (1,0×10²⁰) |
| S11 | fewer than two | **fewer than ten** (H < 5, He < 10–13) |
| S12 | to one or two | **to a handful** |
| S15 | nearly five thousand | **nearly twenty thousand** (19 300) |
| S16 | thousands of photons for every molecule | beze změny (poměr nezávisí na objemu) |
| S17 | about five hundred million | **about two billion** (2,0×10⁹) |
| S19 | about four hundred | **about sixteen hundred** (1 640) |
| S22 | about three hundred and forty | **about thirteen hundred** (1 360) |
| S24 | about a third of a proton's mass | **about one proton's mass** (1,3) |

S12 *„roughly as empty as the space between the stars“* platí v obou
variantách (srovnává hustotu, ne počet).

### 2. S11 + S12 + S16 — horní mez plynu (patří k variantě A)

„Fewer than two“ je jen vodíková mez; helium dává < 2,6–3,2 /cm³ a mluvčí
BASE řekl „less than three matter particles per cubic centimetre“.

- **S12** *From twenty-five billion billion / to one or two.* →
  ```
  From twenty-five billion billion
  to two or three at most.
  ```
- **S16** *That's thousands of photons / for every molecule of gas.* →
  ```
  That's over a thousand photons
  for every molecule of gas.
  ```
  (4 835 / 3,2 = 1 500; je to dolní mez poměru. Kdyby S11 zůstalo jen
  u vodíku, „thousands“ drží: 4 835 / 1,4 = 3 450.)

### 3. S08 — rekord nedoložený, „measured“ nepřesné — nutné

- původně: *The emptiest space ever measured on Earth / is inside a small trap at CERN,*
- navrženo:
  ```
  Some of the emptiest space on Earth
  is inside a small trap at CERN,
  ```

Důvod: nezávislý zdroj, který by past BASE označil za rekord, jsem
nenašel (jen tým o sobě, a to o pozdějším běhu 2018/19), a hustota není
měřená, nýbrž horní mez odvozená z doby držení. Gabrielse 1990 (~115 /cm³)
je horší, takže BASE nejspíš opravdu vede — tvrdit to ale neumíme.
S04 (*„the best vacuum ever made“*) je obecné a může zůstat.

### 4. S39 — ATLAS nesvítil dvěma paprsky — nutné

- původně: *In 2019, the ATLAS experiment at CERN / reported observing exactly that. / Light scattering off light, / in a vacuum.*
- navrženo (plné):
  ```
  In 2019, the ATLAS experiment at CERN
  reported observing it.
  Lead nuclei flew past each other,
  and light from their electric fields
  bounced off light.
  ```
- minimální: jen *„reported observing exactly that.“* → *„reported observing it.“*
  a zbytek nechat; pak ale obraz musí ukázat olověná jádra (viz níž).

### 5. S53 — „behind it“ se čte jako vysvětlení vyrušení — nutné

- původně: *might be behind it.*
- navrženo: *might be behind dark energy.*

### 6. Volitelné zpřesnění (✅ s výhradou, rozhoduje uživatel)

- **S52** *cancel out almost perfectly,* → *would have to cancel out almost perfectly,*
- **S32** *And the first one came as a surprise.* → *And the first clear one came as a surprise.*
- **S48** *because it never thins out.* → *because, as far as we can tell, / it never thins out.*

S07, S20 a S35 opravu nepotřebují; výhrada je v tabulce a v obrazu.

## Co obraz nesmí tvrdit

- **S02 a dál:** nekreslit cukrovou kostku s popiskem „1 cm³“. Ve variantě A
  ukázat v S02 krychli 1 cm vedle kostky (menší), dál už jen centimetrovou krychli.
- **S07:** mezeru nad rtutí nepopisovat jako „perfect vacuum“ / „nothing“;
  jsou v ní rtuťové páry (~4×10¹³ atomů/cm³). Torricelli obracel trubici
  do misky se rtutí — miska patří do obrazu.
- **S08–S11:** past BASE nekreslit jako komoru s vývěvou a manometrem, který
  ukazuje číslo — čerpá se vymrazením (kryopumping) a hustota je **horní mez**
  odvozená z toho, že antiprotony nemizí, ne údaj přístroje. Nekreslit
  anihilaci antiprotonu s molekulou jako něco, co se v pasti stalo (za 405
  dní nebyla pozorována ani jedna). Nepsat „RECORD“. Úbytek 18 → 1 antiprotonu
  nekreslit jako ztráty plynem — šlo o záměrné odběry.
- **S12:** nepsat „interstellar space = 1–2 /cm³“ jako jedno číslo;
  mezihvězdný prostor má fáze od 0,0065 do 10⁶ /cm³.
- **S14–S15:** tepelné fotony stěn při 6 K nekreslit jako viditelné světlo
  (žluté paprsky) — jsou submilimetrové (vrchol 0,47 mm).
- **S18–S20:** nekreslit reliktní záření procházející kovovou stěnou dovnitř
  krabice. V S20 nekreslit malou krabičku s jedním fotonem — „1 foton
  v 50 l“ je průměr přes 50 l, a krabice při 10 mK by měla být velká
  (vlnová délka ~0,3 m).
- **S22:** neutrina mohou procházet stěnou, Zemí i postavou — to sedí.
- **S24:** temnou hmotu nekreslit jako konkrétní částice s popiskem
  (podstata neznámá), a „třetinu protonu“ nekreslit jako rozlomený proton
  — jde o hmotnost, ne o kus částice.
- **S28–S31:** „popping in and out“ (S31), pokud se kreslí, musí být
  označené jako obraz výpočtu, ne jako pozorování.
- **S33–S34:** diagram hladin: 2S½ **nad** 2P½ (posun nahoru). Mezera není
  v měřítku (3×10⁻⁷ vazebné energie by byla neviditelná) — buď výřez s lupou,
  nebo popisek „not to scale“.
- **S35:** Bethe ve vlaku ano; nekreslit Lamba ani Retherforda s ním.
  „Šťouchání“ pole do elektronu je obraz, nekreslit ho jako srážky
  s kuličkami.
- **S37–S39:** **ATLAS nekreslit jako dva laserové paprsky.** Šlo o dvě
  olověná jádra, která se minula bez srážky (ultraperiferní srážka), a fotony
  z jejich elektromagnetických polí se rozptýlily na sobě; výsledkem jsou
  dva fotony v detektoru. S37 (klasické paprsky) může paprsky ukázat — musí
  být ale vizuálně oddělené od S39.
  **Dvě vrstvy oddělit i v obraze** (uživatel 2026-12-13): (1) jádra se
  MINOU, nesmí to vypadat jako srážka ani dotyk; (2) pole kolem jader
  (ne jádra sama) dodají fotony, které se rozptýlí na sobě. Jádra nesmí
  vysílat viditelné paprsky; fotony kreslit jako značku pole/vlnku
  vycházející z pole, ne jako laser z jádra.
- **S40:** nekreslit vakuum jako sklo/hranol, který lomí světlo — bez
  silných polí má index lomu přesně 1.
- **S43:** koláč 68,5 % temná energie, 26,5 % temná hmota, 4,9 % běžná hmota
  (Planck 2018) — v těchto poměrech, ne od oka.
- **S46–S47:** **nekreslit planetu Zemi jako by obsahovala 0,46 / 2,4 / 6,3 mg.**
  Jde o kus *průměrného vesmíru* o objemu Země (obrys koule bez povrchu,
  průhledný). Sloupce 0,46 : 2,44 : 6,33 v měřítku. Temnou energii nekreslit
  jako hromádku látky na vahách (S47 to výslovně popírá).
- **S48:** při růstu krychle zůstane hustota temné energie stejná, tečky
  hmoty řídnou — správně; nepřidávat letopočty ani „w = −1“.
- **S50:** 10⁵⁵ a 10¹²⁰ nekreslit jako sloupce v měřítku vedle naměřené
  hodnoty ani jako „naměřeno“ — jsou to odhady.
- **S53:** žádné „SOLVED“, „dark energy = strong force“; nanejvýš otazník.
  Nekreslit kvarky s gluony jako zdroj rozpínání vesmíru bez otazníku.
- **S20, S30, S35, S50 (zpětná vazba 2026-12-13):** v S20 žádný osamělý foton jako poslední přeživší (průměr, číslo vedle krabice); nulové kmity (S29, S30, S35, S54) kreslit jako rozmazaný pás / oblast rozostření, nikdy jako chvění nebo poskakující elektron; v S50 žádné MEASURED = 1 ani jiná značka naměřené hodnoty vedle odhadů.

## Co zůstalo neověřené

- **Rekord BASE.** Nenašel jsem zdroj mimo tým, který by tvrdil světový
  rekord nejnižší hustoty plynu; nenašel jsem ani lepší konkurenční hodnotu
  (Gabrielse 1990 je horší). Kryogenní prstence (CSR Heidelberg) a XHV při
  pokojové teplotě jsem číselně neověřoval.
- **Citát mluvčího BASE** („less than three matter particles left per cubic
  centimetre“) jen z výňatku vyhledávače, stránka CERN je mrtvá. Mez
  2,6–3,2 /cm³ pro helium je ale spočtená z článku Sellner 2017.
- **Teplota, při které BASE převádí hustotu na tlak**, v článku není; ze
  vzorce v přednášce 2022 vychází ~7,5 K. Hustoty z tlaku při 6,2 K jsou
  proto o ~20 % nadsazené (1,4 vs 1,2 /cm³) — na závěrech nic nemění.
- **Ferrière 2001, Physics Today (Bethe), Nobel 1955, Hobson a kol. 2006,
  Martin 2012** — převzato z `research.md`, v tomto průchodu neotevřeno.
- **Rozpouštěcí kryostaty pod 10 mK** — obecně známé, výrobce ani článek
  neotevřen.
