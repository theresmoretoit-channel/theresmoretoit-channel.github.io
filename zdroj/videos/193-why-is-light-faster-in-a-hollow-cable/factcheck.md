# Fact check — 193 Why Is Light Faster in a Hollow Cable? (scénář 0.3)

Prověřeno 2026-12-07. Posuzuje se jen `script 0.3.md`; `research.md` sloužil
jako mapa, každý ✅ níž stojí na znovu otevřeném zdroji (PDF stažená do
scratchpadu a čtená přes `pdftotext`, citace hledané `grep`em; abstrakty
přes OpenAlex). Čísla jsou **spočítaná** (Python, výpočet je u tvrzení).
Typy: **P** primární, **S** sekundární, **T** terciární.

Hlavní zdroje:

- **[Mal]** Malitson, *Interspecimen comparison of the refractive index of fused silica*, JOSA 55, 1205 (1965) — Sellmeierovy koeficienty
  z databáze refractiveindex.info (`data/main/SiO2/nk/Malitson.yml`: `0.6961663 0.0684043 0.4079426 0.1162414 0.8974794 9.896161`), P
- **[Cid]** Ciddor 1996, vzduch 15 °C, 101,325 kPa, 450 ppm CO₂, vzorec z refractiveindex.info, P
- **[Cor]** Corning SMF-28e+, Product Information PI1463 (2014), P — https://img-en.fs.com/file/datasheet/corning-smf-28eplus-33175.pdf
- **[Hong]** Hong et al., *Real-Time, Fully-Loaded C-band, Low-Latency, Long-Haul Transmission over Hollow-Core Fiber*, ECOC 2025 (Microsoft), P —
  https://www.microsoft.com/en-us/research/wp-content/uploads/2025/10/Real-Time-Fully-Loaded-C-band-Low-Latency-Long-Haul-Transmission-over-Hollow-Core-Fiber.pdf
- **[Pet]** Petrovich, Numkam Fokoua, … Poletti, *Broadband optical fibre with an attenuation lower than 0.1 decibel per kilometre*,
  Nature Photonics 19, 1203–1208 (online 1. 9. 2025), plný text přes Europe PMC (PMC12586140), P
- **[Sab]** Saber & Jiang (Huawei), *Beyond Silica Assumptions: Optical Network Design in the Hollow-Core Era*, arXiv 2607.06877 (2026), S (přehled)
- **[Gao]** Gao et al. (Jinan Univ.), *Four-fold truncated double-nested anti-resonant hollow-core fibers…*, arXiv 2409.13332, P
- **[Coo]** Cooray, Cooray, Rachidi, Rubinstein, *Does light slowdown in dielectric media?*, arXiv 2403.02766v2 (2024), P (preprint)
- **[EO]** Wikipedia, *Ewald–Oseen extinction theorem* (odkazuje na důkaz v Born & Wolf, *Principles of Optics*), T;
  **[Man]** Mansuripur, *The Ewald–Oseen Extinction Theorem*, Optics & Photonics News 9 (1998), arXiv 1507.05234, S
- **[RI]** Wikipedia, *Refractive index*, oddíl Microscopic explanation, T
- **[PF]** ZapperZ, *Do Photons Move Slower in a Solid Medium?*, Physics Forums Insights, 12. 10. 2015, S
- **[Cre]** Cregan et al., *Single-Mode Photonic Band Gap Guidance of Light in Air*, Science 285, 1537 (3. 9. 1999) — **jen abstrakt**, P
- **[Rus]** P. St. J. Russell, *Photonic Crystal Fibers*, Science 299, 358 (2003), plný text, S (přehled od vedoucího bathské skupiny)
- **[Pag]** Pagnoux et al., *Microstructured air-silica fibres: recent developments…*, arXiv 1003.5069, S
- **[Fink]** Fink et al., *Guiding Optical Light in Air Using an All-Dielectric Structure*, J. Lightwave Technol. 17, 2039 (listopad 1999), P
- **[Yeh]** Yeh, Yariv, Marom, *Theory of Bragg fiber*, JOSA 68, 1196 (1978) — abstrakt, P
- **[Rob]** Roberts et al., *Ultimate low loss of hollow-core photonic crystal fibres*, Opt. Express 13, 236 (2005) — abstrakt, P
- **[Pol]** Poletti, *Nested antiresonant nodeless hollow core fiber*, Opt. Express 22, 23807 (22. 9. 2014) — abstrakt, P
- **[Miya]** Miya et al., *Ultimate low-loss single-mode fibre at 1.55 μm*, Electron. Lett. 15 (1979) — abstrakt, P
- **[Kan]** Kanamori et al., *Transmission characteristics and reliability of pure-silica-core single-mode fibers*, J. Lightwave Technol. 4 (1986) — abstrakt, P
- **[NobP]** Nobelova nadace, *Popular information*, fyzika 2009 (PDF), S; **[NobT]** tisková zpráva 6. 10. 2009, P
- **[ETHW]** IEEE Milestone *World's First Low-Loss Optical Fiber for Telecommunications, 1970*, S
- **[Sp]** Wikipedia, *Spread Networks* (cituje WSJ, Forbes, Wired, Lightwave), T
- **[Reg]** The Register, *Microwave versus fibre*, 27. 2. 2013, S
- **[MS22]** Microsoft, *Microsoft acquires Lumenisity…*, 9. 12. 2022, P
- **[Az25]** Azure Networking Blog, *The deployment of hollow core fiber (HCF) in Azure's network*, 20. 3. 2025, P
- **[TG]** TeleGeography, *2023 Mythbusting part 3*, S
- **[OF]** Wikipedia *Optical fiber* (Rayleighův rozptyl), **[Hair]** *Hair*, **[AirD]** *Density of air*, T

**Co se přečíst nepodařilo:** **Feynman Lectures sv. I, kap. 31** —
`feynmanlectures.caltech.edu` vrací Cloudflare 403 přímo i přes WebFetch
(obcházet přes archiv jsem nezkoušel, permission systém to odmítl). Feynmanův
výklad je proto doložen jen zprostředkovaně: [Coo] píše, že to, že pole
v dielektriku se šíří rychlostí c a zpomalení je interakcí s indukovanými
vlnami, *„was pointed out previously by Feynman“*, a [RI] cituje Feynmana
u 90° fázového posunu. Dál: plný text Cregan 1999 (jen abstrakt; délku 3 cm
a rozměry děr beru z [Pag] a [Rus]), plný text Roberts 2005 (jen abstrakt;
hodnotu 1,2 dB/km beru z [Sab]), plný text Poletti 2014 (jen abstrakt;
tloušťku stěn v jeho návrhu jsem neověřil), Chen et al. OFC 2024
(*<0,11 dB/km*) a Sato et al. OFC 2024 (*0,1397 dB/km*) — oboje jen přes
citace a čísla v [Pet]; Kao & Hockham 1966 a Kapron–Keck–Maurer 1970 v originále;
WSJ/Forbes ke Spread Networks (jen přes [Sp]); originální oznámení McKay Brothers.

> **Chyba v `research.md`:** řádek [4.8] tvrdí, že 0,154 dB/km (1985) →
> 0,1397 dB/km je zlepšení „~30 %“. Je to **9,3 %**. Třicet procent sedí jen
> od 0,20 dB/km z roku 1979 (viz S61).

---

## Shrnutí: co ve scénáři změnit

**Neprošlo (❌) — nutno opravit:**

| scéna | problém | navržené znění |
|---|---|---|
| **S61** | **„In forty years … about thirty per cent“ neplatí.** Za posledních čtyřicet let šel rekord plného skla z **0,154 dB/km (1985)** [Kan, Pet] na **0,1396–0,1397 dB/km (2024)** [Pet] — to je **−9,3 %** (1 − 0,1397/0,154). Autoři rekordního dutého vlákna to sami popisují jako *„remained approximately unchanged for more than four decades“* [Pet]. Třicet procent vyjde jen od **0,20 dB/km z roku 1979** [Miya] (1 − 0,1397/0,20 = 30,2 %), tedy za **45 let**; odtud zřejmě „~30 % in four decades“ v přehledu [Sab]. Oprava je navíc silnější pointa. | `You can't clean that out.` / `In the last forty years,` / `the best glass fibre improved` / `by less than ten per cent.` — nebo, chceš-li držet 30 %: `Since 1979,` / `the best glass fibre has improved` / `by only about thirty per cent.` |

**Upravit (⚠️) — tvrzení je nepřesné nebo přestřelené:**

| scéna | problém | navržené znění |
|---|---|---|
| **S18** | „Lags **slightly** behind“ popisuje vlnku chybně a plete se s S20. Ve standardním výkladu (Feynman 31 přes [RI]) je vlna vyzářená vrstvou elektronů daleko pod rezonancí **o čtvrt periody (90°) za** budicí vlnou; *„slightly“* je opožděný až jejich **součet** (S20 „nudged slightly back“). Kvalitativně výklad funguje s jakýmkoli zpožděním mezi 0° a 180°, takže stačí slovo vypustit — kvantifikovat netřeba. Pohlcení s prodlevou to nesugeruje. | `And that little wave is out of step.` / `It lags behind` / `the light that made it.` |
| **S32** | „Doesn't reflect off the glass“ je fyzikálně špatně: při klouzavém dopadu se od skla odrazí **většina** světla (Fresnel), jen ne **úplně** — a ten zbytek při každém odrazu uteče. Proto obyčejná kapilára světlo ztrácí: pro HE₁₁ v křemenné trubici s jádrem 30 µm při 1 550 nm dává Marcatiliho–Schmeltzerův vzorec α ≈ (2,405/2π)²·λ²/a³·(ν²+1)/(2√(ν²−1)) ≈ 154 m⁻¹, tj. **řádově stovky dB na metr** — světlo zmizí na centimetrech. Pointa „drain away“ tedy platí, mechanismus „neodráží se“ ne. | `Light in an air core` / `doesn't bounce cleanly off the glass.` / `Some of it leaks in at every bounce.` / `A plain glass tube` / `just lets the light drain away.` |
| **S34** | „The first one“ (= první *jiné zrcadlo* pro světlo ve vzduchu) je příliš obecné. Duté **kovové** vlnovody předcházely [Pet: *„first experiments for cylindrical, metal, hollow waveguides pre-dated…“*], Braggovo vlákno s nízkoindexovým jádrem navrhli Yeh, Yariv a Marom **1978** [Yeh] a v listopadu 1999 MIT ukázalo dutý vlnovod s dielektrickým zrcadlem (telur + polystyren, 10 µm) [Fink]. Bath (Cregan, 3. 9. 1999) je **první celoskleněné vlákno, které vedlo světlo vzduchem zakázaným pásem** — [Rus]: *„The first such fiber (28) had a simple triangular lattice of holes, and the hollow core was formed by removing seven capillaries“*. | `The first all-glass fibre` / `to keep light in the air` / `came from the University of Bath,` / `in 1999.` |
| **S53** | „For the first time“ je navázáno na výsledek z roku 2025 — jenže tentýž tým **pod rekord skla sestoupil už v březnu 2024**: Chen et al., OFC 2024, *„Hollow core DNANF optical fiber with <0.11 dB/km loss“* (4,12 km, 0,09 ± 0,01 dB/km vložným útlumem, 0,11 OTDR) [Pet, ref. 29 a text], na téže konferenci jako rekord skla 0,1397. [Pet] sám píše, že ta měření na krátkém vlákně nestačila (*„considerably longer fibres are needed“*), takže rok 2025 je první **spolehlivé** měření (15 km). Prvenství tedy nepatří čistě 2025. Navíc šlo o **vlákno na cívce**, ne o kabel. | `So a fibre full of air` / `now loses less light` / `than the best glass we know how to make.` (S51 může zůstat — 0,091 dB/km a 33 km je opravdu výsledek publikovaný v roce 2025.) |

**Volitelná zpřesnění (✅, ale šlo by líp):**

- **S22** — věta je správně (n_g > n), ale mechanismus „proč pulz zaostává víc“
  zůstává implicitní; obavu, že divák pochopí „každá frekvence má své zpoždění
  a hotovo“, zažene jedna fráze o tom, kde se složky sečtou:
  `Glass holds each of them back` / `by a slightly different amount,` /
  `so the spot where they all line up` / `— the pulse itself —` /
  `falls behind even more than the crests.`
- **S16** — *soak up* projde (další věta „jiggles along with it“ interakci
  výslovně říká, nejde o tvrzení o nulové interakci). *Doesn't keep* je
  přesnější a hezky vede do S17 (energie odchází zase ven ve vlnce):
  `So the electron doesn't keep` / `the light's energy.` — rozhodni poslechem.
- **S35** — „each about the size of the light's wavelength“: [Rus] říká
  *„periodic wavelength-scale lattice“*, takže řádově ano. U prvního vlákna
  ale díry měřily **3,5–7 µm** při roztečí 5–10 µm [Pag], tedy několik vlnových
  délek. Přesněji: `each just a few wavelengths across.`
- **S52** — 0,1397 dB/km dává polovinu po **21,5 km**; „about twenty-one“
  je zaokrouhleno dolů, „about twenty-two“ nahoru. Obojí obstojí.
- **S26** — hustotní poměr vychází **1 800×** (15 °C); „about two thousand“
  obstojí, „almost two thousand“ je přesnější.
- **S16 / S44 / S46** — rozhodnutí z `notes.md`: **ponechat** *turned back*
  i *same thing* (zdůvodnění u scén níž); u *soak up* viz výš.

**Počty (70 scén, 93 tvrzení = nadpisů níž, včetně řečnických):** ✅ **88**
prošlo, ⚠️ **4** upravit, ❌ **1** neprošlo.

---

## 1. Háček a dva obrazy (S01–S12)

### S01 — „Almost every message you send spends most of its journey inside a thread of glass.“
[TG]: tvrzení „submarine cables carry over 99% of intercontinental data“ —
*„We can confirm that this is true“* (výhrada: chybí data o satelitech).
Uvnitř kontinentů jdou páteřní i metropolitní sítě po vláknu; rádiový úsek
(Wi-Fi, mobil) je poslední stovky metrů až kilometry. „Most of its journey“
(vzdálenost) proto obstojí i u zprávy do sousedního města. ✅

### S01 — „And in glass, light is slow.“
Uvedení pointy S02 (viz tam). ✅

### S02 — „two hundred thousand kilometres every second“
Efektivní skupinový index SMF-28e+ při 1 550 nm **1,4682** [Cor]; v = 299 792,458 / 1,4682
= **204 190 km/s**. Naměřeno 4,89 µs/km na 161 km trase [Hong] → 204 500 km/s. ✅

### S02 — „only two thirds of its speed in a vacuum“
1/1,4682 = **0,681 c** (2/3 = 0,667). ✅

### S03 — „a cable with nothing in the middle. Just air.“
Azure nasazuje hybridní kabely s 32 dutými vlákny [Az25]; jádro dutého vlákna
je vzduch (při výrobě i plyny, [Pet]). ✅

### S03 — „more than ninety-nine per cent of its top speed“
[Hong]: celková latence smyčky *„1,205.5 μs (~3.35 μs/km)“*; vakuum
3,3356 µs/km → n_g = 3,35/3,3356 = 1,0043 → **99,57 % c**. ✅

### S05 — „Glass slows light down by about a third.“
SMF: 1 − 1/1,4682 = **31,9 %**; čisté křemenné sklo (skupinově, [Mal]) 31,6 %. ✅

### S06 — „Light doesn't get tired. … isn't wading through the glass…“
Řečnické odmítnutí mechanického obrazu, nic netvrdí. ✅

### S07 — „There are two popular pictures“
Obraz „pohlcení a znovuvyzáření“ [PF] nazývá *„A common explanation“*;
cik-cak je běžný laický výklad (tvrzení o oblíbenosti, ne fakt). ✅

### S08 — „light bounces from side to side … longer, zigzag path“
Popis zkoumané představy, ne tvrzení. ✅

### S09 — „Measure the glass on its own, and light in it is about a third slower.“
Ze Sellmeiera [Mal] při 1 550 nm: n = **1,44402**, n_g = n − λ·dn/dλ = **1,46260**
→ 0,6837 c, tedy o **31,6 %** pomaleji. ✅

### S09 — „Measure the finished fibre, and the difference … is less than half a per cent.“
1,4682 / 1,4626 − 1 = **0,38 %** [Cor, Mal]. Pozor: v těch 0,38 % je ještě
**germaniem dopované jádro** (vyšší index jádra, viz S29), takže samotné vedení
(„cik-cak“) přidává ještě méně. Tvrzení ve scéně je tím jen bezpečnější. ✅

### S10 — „The guiding barely matters. The glass does.“
Plyne z S09: ≥ 31,6 z 31,9 procentního bodu dělá materiál. ✅

### S11 — „atoms swallow the light and spit it out again, a moment later“
Popis rozšířené představy [PF] — scéna ji jen představuje. ✅

### S12 — „it isn't how physicists actually work it out“
[PF]: *„This explanation is incorrect and inconsistent with empirical
observations“* (sklo propouští spojité spektrum, index se mění spojitě, grafit
a diamant z týchž atomů mají jiný index). Standardní výklad je klasický
(Lorentzův oscilátor, Ewald–Oseen [EO, Man]). Scénář netvrdí „vyvráceno“,
jen „počítá se to jinak“ — v souladu s rozhodnutím v `notes.md`. ✅

### S12 — „And in it, nothing ever waits.“
Příslib S23–S24 (viz tam). ✅

## 2. Proč sklo zdržuje světlo (S13–S26)

### S13 — „a wave of electric field, rising and falling“
Zjednodušení (EM vlna má i magnetickou složku); na elektrony působí hlavně
elektrické pole [RI]. ✅

### S13 — „about two hundred trillion times a second in a fibre cable“
f = c/λ = 299 792 458 / 1,55·10⁻⁶ = **193,4 THz** (1 310 nm: 228,8 THz). Vztahuje
se k telekomunikačnímu pásmu kolem 1 550 nm, ne ke světlu obecně — a scéna to
říká („in a fibre cable“). ✅

### S14 — „it shakes the electrons in every atom it passes“
[RI]: *„the charges in the material will be ‚shaken‘ back and forth at the same
frequency“*; [Man]: *„sets in motion the resident electrons, whether these
electrons are free or bound“*. ✅

### S15 — „tied to its atom, a bit like a weight on a spring“
Lorentzův model vázaného elektronu = tlumený harmonický oscilátor [RI: odkaz na
*sinusoidally driven harmonic oscillator*]. ✅

### S15 — „a natural rhythm of its own, far faster than the rhythm of the light in the cable“
Sellmeierovy členy [Mal] mají „rezonance“ na **68,4 nm a 116,2 nm** (UV) a
**9,896 µm** (IR). Frekvence: 4,38 PHz a 2,58 PHz proti 193 THz → **22,7× a 13,3×
výš**. IR člen (30,3 THz, **0,16× frekvence světla**) je **nižší** — ale to není
elektron, nýbrž kmitání vazby Si–O (ionty, mřížka). Rozpad n² − 1 = 1,0852
při 1 550 nm: UV členy **+0,6975 a +0,4102**, IR člen **−0,0226**. Bez IR členu by
n bylo 1,4518 místo 1,4440: **fázové zpomalení dělají celé elektrony v UV**, IR
ionty ho dokonce mírně snižují (jsou buzeny *nad* svou rezonancí). Ke skupinovému
indexu IR člen naopak přidá ~+0,008 (1,4544 → 1,4626), tj. ~2 % zpoždění navíc.
Věta mluví o **elektronu**, takže platí. (Sellmeierovy konstanty jsou efektivní
parametry fitu, ne přesné absorpční čáry — na řádu to nic nemění.) ✅

### S16 — „So the electron doesn't soak up the light's energy. It just jiggles along with it.“
Hluboko pod rezonancí kmitá oscilátor prakticky ve fázi s budící silou a
absorpční (kvadraturní) složka je zanedbatelná: energii během periody bere
a vrací, **čistě** si nic neponechá. [RI]: 180° by znamenalo absorpci, normální
lom skla odpovídá ~90°. „Soak up“ = pohltit a ponechat, což se neděje;
druhá věta interakci výslovně říká, takže nulová interakce z textu neplyne.
Viz volitelné *doesn't keep*. ✅

### S16 — „That's a big part of why glass is clear.“
Mimo rezonanci = slabá absorpce; k průhlednosti přispívá i to, že amorfní sklo
je na škále vlnové délky homogenní (rozptyl do stran se vyruší). „A big part“
je správně opatrné. ✅

### S17 — „a shaking electron is a tiny antenna … a little wave of its own, at the same frequency“
[RI]: *„The charges thus radiate their own electromagnetic wave that is at the
same frequency, but usually with a phase delay“*; [Man] totéž. ✅

### S18 — „that little wave is out of step. It lags slightly behind the light that made it.“
**Out of step / lags** ✅ ([RI]: *„If the electrons emit a light wave which is
90° out of phase with the light wave shaking them, it will cause the total light
wave to travel slower. This is the normal refraction of transparent materials
like glass“*). **„Slightly“** ⚠️ — čtvrt periody není „mírně“; mírně je opožděný
součet (S20). Představu pohlcení s prodlevou to nevyvolává. Návrh v tabulce. ⚠️

### S19–S20 — „The sum is the same wave, nudged slightly back. Its crests arrive a fraction later…“
Malá vlna zpožděná o 90° přičtená k velké dá vlnu téže frekvence se
**zpožděnou fází** a (v prvním řádu) stejnou amplitudou — přesně Feynmanův
argument tenké vrstvy (přes [RI], [Coo]). ✅

### S21 — „light passes millions of atoms in every millimetre“
Křemenné sklo: ρ = 2,20 g/cm³, M(SiO₂) = 60,08 g/mol → 2,21·10²⁸ molekul/m³ →
6,6·10²⁸ atomů/m³ → průměrná vzdálenost (6,6·10²⁸)^(−1/3) = **0,25 nm** →
podél paprsku **~4 miliony atomů na milimetr**. „Atoms“ místo „layers“
(oprava z 0.1) je správně. ✅

### S21 — „Nudge after nudge, the crests fall further and further behind.“
Fázové zpoždění roste lineárně s tloušťkou: φ = ω(n − 1)L/c. ✅

### S22 — „a real signal … is a short pulse, made of a narrow range of frequencies“
Fourier; modulovaný signál v pásmu 1 550 nm má šířku desítek GHz proti 193 THz. ✅

### S22 — „Glass holds each of them back by a slightly different amount, and the pulse as a whole falls behind even more than the crests.“
Obálka pulzu leží tam, kde jsou složky ve fázi; protože fázové zpoždění roste
s frekvencí (dn/dω > 0, normální disperze), posouvá se to místo pomaleji než
hřebeny: n_g = n + ω·dn/dω. Čísla: čisté sklo **n = 1,4440, n_g = 1,4626** [Mal]
(rozdíl 1,3 %); vlákno n_g = 1,4682 [Cor]. „Even more“: nadbytek zpoždění
0,4626 proti 0,4440, tedy o ~4 % víc. (Pozor, srovnání „1,468 vs 1,444“ ze
zadání míchá skupinový index *vlákna* s fázovým indexem *čistého skla*;
konzistentní dvojice je 1,4626/1,4440.) Text nepíše, že by zpoždění každé
frekvence bylo už celé vysvětlení; zpřesnění je volitelné. ✅

### S22 — „That's the delay that matters in a cable.“
Latence se počítá ze skupinového indexu — [Cor] uvádí právě *„Effective Group
Index“*, [Sab] *„group index … ∼1.47“*. ✅

### S23 — „The individual waves in this picture travel at the full speed of light. But they don't travel alone.“
Ewaldův–Oseenův extinkční teorém (Oseen 1915, Ewald 1916, důkaz v Born & Wolf)
je **standardní klasický výsledek**, ne okrajová interpretace. [EO]: *„the light
in the glass is a superposition of the original light wave, and the light waves
emitted by oscillating electrons… Individually, each of these waves travels at
the speed of light in vacuum, not at the (slower) speed of light in glass. Yet
when the waves are added up, they surprisingly create only a wave that travels
at the slower speed.“* [Man]: *„The net field is indeed the sum of the incident
beam and the radiated field of the oscillating electrons, but the latter field
completely masks the former.“* [Coo] (preprint, ale v souladu s teorémem):
*„Both the incident wave and the secondary waves travel at the speed of light in
vacuum“* a v závěru *„the apparent reduction … is due to interference effects,
rather than an actual decrease in propagation speed“*. Znění „the individual
waves **in this picture**“ je přesně v rozsahu toho, co zdroje říkají (o
jednotlivých vlnách v mikroskopickém popisu, ne o „žádné části světla“). ✅

### S24 — „Nothing stops. Nothing waits. What falls behind is the sum.“
Viz S23; zpoždění je fázové a vzniká skládáním. (Elektron reaguje s fázovým
posunem, ale nic se „nezadrží a nepustí“ — na rozdíl od S11.) ✅

### S25 — „glass is dense … light ends up a third slower than in a vacuum“
n − 1 je úměrné hustotě oscilátorů (viz S26: poměr (n−1) sklo/vzduch 1 625 proti
hustotnímu poměru 1 800); 31,9 % [Cor]. ✅

### S26 — „Air has electrons too, but it's about two thousand times less dense.“
Sklo 2 200 kg/m³ / vzduch 1,225 kg/m³ (15 °C, [AirD]) = **1 796×** (20 °C: 1 827×).
Elektronů na gram je v obou téměř stejně (vzduch 14,46 e⁻ / 28,97 g/mol = 0,499;
SiO₂ 30/60,08 = 0,499), takže i hustota elektronů je ~1 800× nižší. ✅ (viz volitelné)

### S26 — „It slows light down by less than three hundredths of a per cent.“
[Cid] při 1 550 nm: n − 1 = **2,733·10⁻⁴**, skupinově n_g − 1 = 2,745·10⁻⁴ →
zpomalení **0,0274 %** < 0,03 %. Srovnává se skupinová rychlost při téže vlnové
délce jako u skla. ✅

## 3. Jak udržet světlo ve vzduchu (S27–S47)

### S27–S28 — „Take the glass out. Except the glass is what holds the light in.“
[NobP]: vlákno drží světlo, protože jádro má vyšší index než okolí. ✅

### S29 — „a core of glass that slows light slightly more than the glass around it“
SMF-28e+: jádro 8,2 µm, NA 0,14 [Cor] → Δn ≈ NA²/(2n) ≈ 0,0068 (≈ 0,5 %); jádro
je dopované germaniem ([OF]: *„GeO₂ dopant is used to increase the refractive
index of the fiber core“*). „Slightly“ sedí. ✅

### S30 — „at a shallow angle can't get out … reflects back in, completely … for kilometres“
Totální odraz: NA 0,14 → mezní klouzavý úhel uvnitř jádra asin(0,14/1,45) ≈ 5,5°.
Odraz je úplný (ztráty vlákna dělá rozptyl a absorpce, ne rozhraní). Paprskový
obraz u jednovidového vlákna je zjednodušení, pro scénář přijatelné. ✅

### S31 — „only works when the core is the slower part … Make the core out of air, and it's the other way round.“
Vzduch 1,0003 < sklo 1,444: totální odraz z jádra do skla neexistuje. ✅

### S32 — „doesn't reflect off the glass. It leaks into it. A plain glass tube just lets the light drain away.“
Viz tabulka: částečně se odráží (při klouzavém dopadu většina), uteče zbytek při
každém odrazu; obyčejná kapilára 30 µm má útlum řádově stovky dB/m
(Marcatili–Schmeltzer, výpočet v tabulce). Pointa platí, „doesn't reflect“ ne. ⚠️

### S33 — „you need a different kind of mirror“
[Rus]: *„all wavelength-scale periodic structures exhibit ranges of angle and
color (‚stop bands‘) where incident light is strongly reflected“*. ✅

### S34 — „The first one came from the University of Bath, in 1999.“
Cregan et al., Science 285, 1537, 3. 9. 1999 [Cre], Bath. Jako „první vlákno
vedoucí světlo vzduchem pomocí zakázaného pásu“ ✅ [Rus]; jako „první zrcadlo,
které drží světlo ve vzduchu“ ne — kovové duté vlnovody dřív [Pet], Braggovo
vlákno navrženo 1978 [Yeh], dielektrický dutý vlnovod MIT listopad 1999 [Fink].
(Bath sám měl v roce 1998 PBG vlákno, ale s převážně skleněným jádrem [Rus, Pag].) ⚠️

### S35 — „riddled with holes, in a precise lattice, each about the size of the light's wavelength“
[Rus]: *„a simple triangular lattice of holes“*, *„periodic wavelength-scale
lattice“*; [Pag]: d = 3,5–7 µm, Λ = 5–10 µm, plnění vzduchem ~45 %. Řádově ano,
doslova spíš „několik vlnových délek“ (volitelné). ✅

### S36 — „creates a band of frequencies that can't travel through it … the light stays in the air“
[Cre]: *„Only certain wavelength bands are confined and guided down the fiber,
each band corresponding to the presence of a full two-dimensional band gap in
the photonic crystal cladding.“* (Přesně jde o mimorovinný zakázaný pás pro
daný podélný vlnový vektor; pro diváka „band of frequencies“ správně.) ✅

### S37 — „That first fibre carried light about three centimetres.“
[Pag]: *„Even if propagation of light was only demonstrated over a length of
fibre as short as 3cm“*. Jediný (sekundární) zdroj, plný text [Cre] nečten. ✅

### S38 — „Over the next few years it got much better, and then it hit a wall.“
13 dB/km (2002, [Rus]: *„The best reported attenuation in hollow-core PCF is
13 dB/km“*) → **1,2 dB/km** (2005, [Sab]: *„reached about 1.2 dB km⁻¹“*) — a dál
se bandgap vlákna nedostala ([Sab]: *„for most of two decades it underdelivered“*). ✅

### S38 — „tiny ripples, frozen in when the fibre was drawn. They scattered the light“
[Rob] abstrakt: *„the ultimate limit to the attenuation of such fibres is
determined by surface roughness due to frozen-in capillary waves“*. ✅

### S38 — „it still lost far more of it than ordinary fibre“
1,2 / 0,2 = **6×** horší než standardní vlákno. ✅

### S39 — „The way forward … was to use less glass, not more.“
[Sab]: *„The decisive change was a change of guidance mechanism. Anti-resonant
fibers confine light by anti-resonant reflection from a few thin glass membranes“*. ✅

### S40 — „In 2014, Francesco Poletti, at the University of Southampton, proposed a fibre…“
[Pol], Optics Express 22. 9. 2014: *„We propose a novel hollow core fiber
design… We demonstrate through numerical simulations…“* — byl to opravdu
**návrh** (simulace), ne vyrobené vlákno. Poletti: ORC, University of
Southampton [Pet, afiliace]. ✅

### S40 — „a ring of thin glass tubes, with smaller tubes nested inside them“
[Pol]: *„nested and non-touching antiresonant tube elements arranged around a
central core“* — to je **NANF** (v každé trubičce jedna menší), ne pozdější
**DNANF** (dvě vnořené, [Pet]: *„5 sets of nested tubes“*, velká/střední/malá).
Věta Polettimu DNANF nepřipisuje. „Almost nothing around the core but“ —
trubičky jsou přichycené k silnému vnějšímu plášti, ale kolem jádra opravdu
nic jiného není. ✅

### S41 — „about half a micrometre thick“
[Pet]: *„The membrane thicknesses for all tubes were around 500 nm, tailored to
centre the fundamental antiresonance window at 1,550 nm“*. Číslo je z rekordního
DNANF (2024–2025); tloušťku v Polettiho návrhu z 2014 jsem neověřil (jen
abstrakt), pro 1 550 nm ale vychází ze stejné podmínky. ✅

### S41 — „A tiny fraction of the width of a human hair.“
Vlas 20–120 µm [Hair] → stěna je **40× až 240× tenčí**. ✅

### S42–S43 — „A bubble's colours come from its thinness … add up for some colours and cancel for others“
Interference na tenké vrstvě; [Pol]: *„coherently reflecting surfaces“*. ✅

### S44 — „At the right thickness … the glass wall becomes a poor route out. Most of the light is turned back into the hollow core.“
Podmínka [Pet]: f = 2t√(n² − 1)/λ; rezonance (stěna propouští) pro celé f.
Pro t = 0,5 µm: první rezonance λ = 2·0,5·1,042 = **1,04 µm**; 1 550 nm leží
v základním antirezonančním okně (naměřeno 1 250–1 730 nm pod 0,2 dB/km [Pet]).
V antirezonanci se odrazy od obou ploch membrány sčítají, takže membrána
odráží: [Sab] *„anti-resonant reflection from a few thin glass membranes“*,
[Pet] *„antiresonances and inhibited coupling effects in sub-wavelength-thick,
core-surrounding membranes“*. „Turned back“ tedy odpovídá popisu odrazem
(model ARROW); „stays in the hollow core“ by bylo taky správně, ale nic
neopravuje. „Most“ je spíš podhodnocení. Doporučení: **ponechat**. ✅

### S45 — „held in by reflections from those thin glass films, shaped by interference“
Viz S44, [Pol], [Sab]. ✅

### S46 — „The same thing that slows light inside glass is what keeps it out of the glass.“
Obhajitelné doslova, nejen jako zkratka: odraz od skla **je** podle
mikroskopického výkladu tvořen týmiž sekundárními vlnami elektronů, jen
vyzářenými dozadu — [Coo]: *„the reflected wave caused by the impedance
discontinuity at the boundary of the dielectric medium arises from secondary
waves moving in the direction opposite to the incident wave“*; [EO]: teorém
*„underlies the common understanding of scattering (as well as refraction,
reflection, and diffraction)“*. Zpomalení = dopředné sekundární vlny +
interference; zrcadlo membrány = zpětné sekundární vlny + interference.
Doporučení: **ponechat** „same thing“. ✅

### S47 — „only about one part in ten thousand of the light is inside the glass“
[Gao] (DNANF, Jinan): *„~99.99% of light is confined within an air core“* →
1 : 10 000 (podíl výkonu). „In the best designs“ sedí (DNANF). ✅

### S47 — „The rest travels through air, at more than ninety-nine per cent of its speed in a vacuum.“
Viz S03: 99,57 % c [Hong]. ✅

## 4. Útlum a Kao (S48–S62)

### S49 — „Every fibre loses light as it goes.“
✅ (triviální).

### S49 — „In standard fibre, half the light is gone after about fifteen kilometres.“
Polovina = 3,0103 dB; [Cor] max. **0,19–0,20 dB/km** při 1 550 nm →
3,0103/0,20 = **15,1 km** (0,19 → 15,8 km). Jde o standardní vlákno, ne o
rekordní sklo (to je S52). [NobP]: *„Today 95 percent of the light remains after
… a full kilometer“* (= 0,22 dB/km → 13,7 km). ✅

### S50 — „For years, it lost far more light than plain glass.“
1999: 3 cm; 2002: 13 dB/km [Rus]; 2005: 1,2 dB/km [Sab]; teprve kolem 2024 pod sklem
[Pet: *„Over the last 6 years … decreased by an order of magnitude“*]. ✅

### S51 — „in 2025, a team from Microsoft and the University of Southampton reported…“
[Pet]: autoři *„Microsoft Azure Fiber, Romsey, UK“* a *„Optoelectronics Research
Centre, University of Southampton“*; online **1. 9. 2025**. ✅

### S51 — „keeps half its light for thirty-three kilometres“
[Pet]: *„measured loss of 0.091 dB km⁻¹ at 1,550 nm“*, vlákno **15 km**;
3,0103/0,091 = **33,1 km**. ✅

### S52 — „The best solid glass fibre ever made manages about twenty-one.“
[Pet] srovnává se *„pure silica core fibre (PSCF) with the lowest loss reported
so far (0.1397 dB km⁻¹ at 1,550 nm; Sato et al.)“* — tedy **stejná vlnová délka
a stejný druh rekordu** (výzkumné vlákno). 3,0103/0,1397 = **21,5 km**. ✅

### S53 — „For the first time, a cable full of air lost less light than the best glass…“
Fakt „duté < nejlepší sklo“ ✅; prvenství roku 2025 ⚠️ — Chen et al. OFC 2024
*<0,11 dB/km* (citováno a rozebráno v [Pet]). A je to vlákno, ne kabel. ⚠️

### S54–S55 — „go back to 1966 … After just twenty metres, ninety-nine per cent of the light was gone.“
[NobP]: *„after just 20 meters, only 1 percent of the light that had entered the
glass fiber remained“*; [NobT]: *„compared to only 20 meters for the fibers
available in the 1960s“*. Odpovídá ~1 000 dB/km ([ETHW]: *„The very best bulk
optical glasses of the day had attenuations of approximately 1,000 dB/km“*;
20 dB na 20 m = 1 %). ✅

### S56 — „Charles Kao, an engineer in England“
[NobP]: *„Educated as an electronics engineer … employed at the Standard
Telecommunication Laboratories“*; [NobT]: *„Standard Telecommunication
Laboratories, Harlow, UK“*. ✅

### S56 — „argued that the idea wasn't the problem. Impurities in the glass were.“
[NobP]: *„In January 1966, Kao presented his conclusions. It was not
imperfections in the fiber thread that was the main problem, instead it was the
glass that had to be purified.“* ✅

### S57 — „pure enough to keep one per cent of the light after a whole kilometre, and fibre could carry phone calls“
[NobP]: *„Their goal was that at least 1 percent of the light that entered a
glass fiber would remain after it had travelled 1 kilometer“* (= 20 dB/km).
Účel telefonní: [ETHW] — požadavek 20 dB/km přišel od *„the British Post Office“*
(tehdejší telefonní operátor). ✅

### S58 — „Four years later, Corning made a fibre that did it.“
[ETHW] (milník „…1970“): *„inventing an optical fiber with attenuation of 17
dB/km“* < 20 dB/km. Pozor, [NobP] píše *„After four years, 1971“* — vnitřně
nekonzistentní (1966 + 4 = 1970); IEEE uvádí 1970. „Four years later“ platí v
obou verzích. ✅

### S58 — „Kao later won a Nobel Prize.“
[NobT]: fyzika 2009, *„one half to Charles K. Kao“*. ✅

### S59 — „decades of cleaner and cleaner glass, until the glass itself became the limit“
[Miya] 1979: 0,20 dB/km, *„this loss reaches the ultimate lower loss limit of
silica-based optical glass fibre“*; [OF]: *„In silica fibers attenuation is
determined by intrinsic mechanisms: Rayleigh scattering and infrared absorption“*. ✅

### S60 — „Even perfectly pure glass has tiny frozen ripples in its density. They scatter light“
[OF]: Rayleighův rozptyl ve vlákně *„originates from the density fluctuations
driven by the fictive temperature of the glass“* (fluktuace zamrzlé při
tuhnutí); [Sab]: *„Rayleigh scattering (∝ λ⁻⁴), which dominates the loss
budget“*. „Perfectly pure“ = vnitřní mez materiálu (k ní ještě IR absorpce,
[OF]). ✅

### S60 — „the same way air scatters sunlight and turns the sky blue“
Táž fyzika (Rayleighův rozptyl na nehomogenitách ≪ λ, ∝ λ⁻⁴); [OF] u vlákna,
Wikipedia *Diffuse sky radiation*: *„the sky is blue due to Rayleigh
scattering“*. ✅

### S61 — „You can't clean that out.“
Čištěním ne; trochu jde snížit jen fiktivní teplotou skla ([OF]: alkalické
dopanty) — odtud těch pár procent za 40 let. ✅

### S61 — „In forty years, the best glass fibre improved by only about thirty per cent.“
**0,154 dB/km (1985) → 0,1396 dB/km (2024)** [Pet, Kan] = **−9,3 %** za 39 let.
30 % vychází jen **0,20 (1979, [Miya]) → 0,1397 (2024)** = −30,2 % za 45 let.
Mezikrok: Nagayama 2002 0,1484 dB/km [Pet ref. 34] → 2024 jen −5,9 %. Viz tabulka. ❌

### S62 — „The way past the limit of glass wasn't better glass. It was less of it.“
[Pet]: *„Having failed in many decades to identify and synthetize a more
transparent glass than silica, a potential route … is to avoid the scattering
and absorptions introduced by the glass“*. ✅

## 5. Kde na tom záleží (S63–S70)

### S63 — „about one and a half milliseconds for every thousand kilometres“
4,897 µs/km (SMF, z [Cor]) − 3,35 µs/km (duté, [Hong]) = **1,55 µs/km → 1,55 ms
na 1 000 km jedním směrem**. [Hong] naměřil *„~1.54 ms per 1000 km“* a v abstraktu
*„>1.5 ms per 1000 km“*. „Compared with standard fibre“ správně omezuje. ✅

### S64 — „For most of us, nothing we'd ever notice. For some people, everything.“
Řečnické. ✅

### S65 — „In 2010, a company spent around three hundred million dollars“
[Sp]: *„laid at a cost of US$300 million, was unveiled in June 2010“* (cituje
WSJ a Forbes). ✅

### S65 — „a straighter glass cable from Chicago to New Jersey, for stock traders“
[Sp]: Chicago–Carteret (NJ), *„along a route as close to straight as possible“*;
*„customers are primarily firms engaged in high-frequency trading“*. ✅

### S65 — „A round trip took thirteen milliseconds.“
[Sp]: *„estimated roundtrip time along the dark fiber line … is 13 milliseconds“*;
2012 z 13,1 na 12,98 ms. Kontrola: 827 mil = 1 331 km, 2 × 1 331 × 4,897 µs =
**13,04 ms**. Round trip ✅

### S66 — „Within three years, microwave towers beat it … About eight milliseconds.“
[Reg] 27. 2. 2013: McKay Brothers *„can now roundtrip a signal between suburban
Chicago and New Jersey in only 8.23 milliseconds“* (proti Spread 12,98 ms).
Červen 2010 → únor 2013 = 2 roky 8 měsíců. Round trip, srovnatelná trasa
(Aurora–Newark). ✅

### S67 — „even a hollow fibre, laid along that same cable route, would still lose to the towers“
2 × 1 331 km × 3,35 µs/km = **8,92 ms** tam a zpět proti 8,23 ms (2013), resp.
8,11 ms (2015, 2 × 4,056). Dokonce i **vakuum** po trase Spread by dalo 8,88 ms —
rozhoduje délka trasy, ne médium. ✅

### S67 — „A straight line through air is hard to beat.“
Viz výpočet výš. ✅

### S68 — „Microsoft bought the Southampton company behind the technology in 2022.“
[MS22], 9. 12. 2022: *„Microsoft announced it has acquired Lumenisity® Limited“*,
*„formed in 2017 as a spinoff from the … Optoelectronics Research Centre (ORC) at
the University of Southampton“*, produkt *„NANF® CoreSmart® HCF cable“*. (Sídlo
je Romsey u Southamptonu — „Southampton company“ jako zkratka obstojí.) ✅

### S68 — „It's now bringing hollow fibre into its data-centre network.“
[Az25] (20. 3. 2025): *„HCF is now operational and carrying live customer
traffic in multiple Microsoft Azure regions“*, propojení dvou datacenter dvěma
trasami přes 20 km; [Pet], competing interests: *„Microsoft currently uses
hollow core fibres of the type discussed in this paper within their own private
network.“* Formulace je spíš opatrnější než skutečnost. ✅

### S69 — „For half a century, the way to send light further was to make glass cleaner.“
1970 (17 dB/km) → 2024 (0,1397) = 54 let. ✅

### S69 — „What finally beat it was mostly nothing.“
99,99 % světla ve vzduchu [Gao]; vzduch není „nic“, ale „mostly“ to kryje. ✅

### S70 — „Most long-distance internet traffic still travels through glass“
[TG] (99 % mezikontinentálního provozu po podmořských kabelech); páteřní sítě
na souši jsou optické. ✅

### S70 — „at about two thirds of light speed“
Skupinová rychlost signálu ve standardním vlákně 0,681 c [Cor]. ✅
