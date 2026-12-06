# Fact check — 191 What Happens When AI Learns From AI? (scénář 0.2)

> **Zapracováno ve scénáři 0.3 (2026-12-05):** všechny ❌ i ⚠️ v navrženém
> znění, s drobnými úpravami: S36 „for about a year“ (data nové studie
> končí 2026-Q1), S37 „of everything online“ místo *online content*
> (homograf *content* pro Kokoro), S05 „there the excerpt ends“. S22–S28
> zůstávají u **rozptylu** („spread“), diagram ho musí kreslit taky; S21
> měří ocasy **od středu aktuální křivky**; generátor s `ddof=1`.
> Nadpisy níž citují znění 0.2.

Prověřeno 2026-12-05. Posuzuje se jen `script 0.2.md` (59 scén). `research.md`
sloužil jako mapa; každý ✅ níž stojí na **znovu otevřeném zdroji** (staženo
do scratchpadu, PDF čteno přes `pdftotext -layout`, citace hledány `grep`em,
ne pamětí). Simulace jsou **přepočítané od nuly** v
`research-sim/factcheck_sim.py` (seed 191 a 2026), skripty z rešerše jen
porovnány. Typy: **P** primární, **S** sekundární, **T** terciární.

Zdroje:

- **[Nat]** Shumailov, Shumaylov, Zhao, Papernot, Anderson, Gal: *AI models collapse when trained on recursively
  generated data*, Nature 631, 755–759, publ. 24. 7. 2024 (HTML, Theorem 3.1, Example 1, Discussion), P —
  https://www.nature.com/articles/s41586-024-07566-y
- **[Sup]** totéž, Supplementary Information (PDF; Example 1 s Gen 3 a 7, Theorem 3.2 a důkaz), P —
  https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-024-07566-y/MediaObjects/41586_2024_7566_MOESM1_ESM.pdf
- **[Cur]** preprint *The Curse of Recursion*, arXiv 2305.17493 v3 (kap. 3, 5.2 — nastavení LLM pokusu), P —
  https://arxiv.org/abs/2305.17493
- **[MAD]** Alemohammad a kol., *Self-Consuming Generative Models Go MAD*, arXiv 2307.01850 v1 (kap. 3.1, příloha A), P —
  https://arxiv.org/abs/2307.01850
- **[Wiki]** Wikipedia, *Somerset towers* (zdrojový článek vstupního odstavce, dohledán přes API), T —
  https://en.wikipedia.org/wiki/Somerset_towers
- **[G25]** Graphite, *More Articles Are Now Created by AI Than Humans*, 14. 10. 2025 — **na stránce označeno
  jako překonané** novější studií, P (data firmy) —
  https://graphite.io/five-percent/more-articles-are-now-created-by-ai-than-humans
- **[G26]** Graphite, *AI Now Writes as Many Online Articles as Humans*, 15. 5. 2026, vč. čtvrtletních dat
  (Google Sheets, staženo jako CSV), P (data firmy) —
  https://graphite.io/research/ai-now-writes-as-many-online-articles-as-humans-do
- **[GPT3]** Brown a kol., *Language Models are Few-Shot Learners*, arXiv 2005.14165 (tab. 2.2), P
- **[E22]** Europol Innovation Lab, *Facing reality? Law enforcement and the challenge of deepfakes*, PDF
  z archivu 28. 4. 2022 (CreationDate 26. 4. 2022), str. 5, pozn. 4, P —
  http://web.archive.org/web/20220428122145/https://www.europol.europa.eu/cms/sites/default/files/documents/Europol_Innovation_Lab_Facing_Reality_Law_Enforcement_And_The_Challenge_Of_Deepfakes.pdf
- **[E24]** totéž, aktuální PDF na webu Europolu (CreationDate 31. 1. 2024), P —
  https://www.europol.europa.eu/cms/sites/default/files/documents/Europol_Innovation_Lab_Facing_Reality_Law_Enforcement_And_The_Challenge_Of_Deepfakes.pdf
- **[Phi4]** Abdin a kol., *Phi-4 Technical Report*, arXiv 2412.08905 v1, 12. 12. 2024 (kap. 2.2, 3.1, 3.2,
  tab. 3–5, obr. 2), P; **[MSb]** Microsoft Tech Community, *Introducing Phi-4*, 12. 12. 2024, P
- **[Ger]** Gerstgrasser a kol., *Is Model Collapse Inevitable?*, arXiv 2404.01413 v2 (v1 1. 4. 2024;
  Theorem 2, rovnice 3–4, tab. 2), P
- **[Doh]** Dohmatob, Feng, Subramonian, Kempe, *Strong Model Collapse*, arXiv 2410.04840 v2 (abstrakt, úvod), P
- **[Feng]** Feng a kol., *Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification*,
  arXiv 2406.07515 (abstrakt přes arXiv API), P
- **[Sch]** Schaeffer a kol., *Position: Model Collapse Does Not Mean What You Think*, arXiv 2503.03150
  (abstrakt přes arXiv API), P
- **[L3]** Llama Team (Meta), *The Llama 3 Herd of Models*, arXiv 2407.21783 v3 (kap. 4 — syntetická data), P
- **[Sim]** naše simulace `research-sim/factcheck_sim.py` (numpy, 10 000 běhů, seed 191 a 2026)

**Co jsem přímo nečetl:** plné texty [Feng] a [Sch] (jen abstrakty); knihu
Niny Schick (scénář o ní tvrdí jen, že na ni vede poznámka — to je ověřené
z [E22]); kód autorů na Zenodo (nedá se z něj ani z textu vyčíst, ze kterého
režimu je Example 1, viz S03). Studii Chen/Zaharia/Zou o „hloupnoucím
ChatGPT“ jsem znovu neotevíral — scénář ji necituje.

---

## 0. Simulace přepočítané od nuly

Skript `research-sim/factcheck_sim.py`, výstup níž. Gaussovka: N(0, 1),
n = 100 bodů na generaci, **nestranný odhad rozptylu (ddof = 1)** — stejně
jako Theorem 3.1 [Nat] („unbiased sample mean and variance estimators“),
R = 10 000 běhů, 1 000 generací. Porovnání s `research-sim/*.py`: slovník
dává se seedem 191 **bit po bitu stejná čísla** (8 603 slov v 1. generaci —
stejný algoritmus, stejné volání RNG), gaussovka v definici B (viz níž) taky
(0,01028 % → 26,3×); `gauss.py` počítá ocas jinak (průměr přes běhy kolem
původního středu) a dává úplně jiné číslo.

**Slovník** (V = 10 000, Zipf p ~ 1/r, M = 100 000 slov; 200 opakování první
generace na každý seed):

| | seed 191 | seed 2026 |
|---|---|---|
| ztracený podíl slovníku po 1. generaci (medián, rozsah) | **14,41 %** (13,57–15,34) | **14,35 %** (13,51–15,35) |
| původní pravděpodobnost ztracených slov | **2,16 %** (2,01–2,34) | **2,16 %** (1,99–2,34) |
| nejčastější ztracené slovo (pořadí; očekávané výskyty na 100 000 slov) | č. 1 030+; ≤ 9,9× | č. 834+; ≤ 12,3× |
| slova s očekávaným počtem < 10 na 100 000 slov | 89,8 % slovníku | 89,8 % |

**Gaussovka, nahrazování, nestranný odhad** (seed 191 / seed 2026; teorie
z log-náhodné procházky: krok E[log] = −0,01014, sd 0,1429):

| gen. | medián rozptylu | medián šířky (sd) | průměr rozptylu | průměr sd | běhů s rozptylem < 0,1 | běhů se sd < 0,1 | běhů s rozptylem > 1 | max. rozptyl | medián \|μ\| | rozptyl všech běhů dohromady |
|---|---|---|---|---|---|---|---|---|---|---|
| 50 | 0,597 / 0,615 (teorie 0,602) | 0,77 / 0,78 | 0,97 / 1,03 | 0,87 / 0,89 | 4,1 / 3,7 % | 0 | 31 / 32 % | 21 / 29 | 0,44 / 0,43 | 1,46 / 1,54 |
| 100 | **0,357 / 0,370** (teorie 0,363) | **0,60 / 0,61** | **0,97 / 1,01** | **0,76 / 0,79** (teorie 0,777) | 19 / 18 % | 0,6 % | **23 / 25 %** | 104 / 49 | 0,56 / 0,56 | **1,97 / 2,07** (teorie 2,0) |
| 500 | 0,0065 / 0,0065 | 0,08 | **0,68 / 0,72** | 0,28 | 81 % | 55 % | 5,5 / 5,3 % | 658 / 469 | 0,78 / 0,80 | 5,2 / 5,4 |
| 1 000 | 4,2·10⁻⁵ / 3,8·10⁻⁵ | 0,006 | **3,46 / 0,25** | 0,10 / 0,08 | **95,5 / 96,1 %** (teorie 95,9) | **88,6 / 89,0 %** (teorie 89,0) | 1,4 / 1,2 % | **30 230 / 547** | 0,80 / 0,82 | 9,9 / 6,9 |

**Ocas „za 3σ“ — obě definice** (původně 0,2700 %):

| gen. 50 | seed 191 | seed 2026 | teorie |
|---|---|---|---|
| **B:** kolem **aktuálního** středu, mediánový běh: P(\|X − μₙ\| > 3) | 0,0103 % → **26,3×** vzácnější | 0,0130 % → **20,7×** | ~24× (sd 0,776) |
| **A:** kolem **původního** středu (pevné hrany 0 ± 3), medián přes běhy | 0,0706 % → **3,8×** | 0,0864 % → **3,1×** | — |
| A, **průměr** přes běhy | 2,59 % → **10× ČASTĚJŠÍ** | 2,83 % → 10× častější | — |

**10 % čerstvých hodnot** (10 ze 100 bodů v každé generaci nově z N(0, 1)):
medián rozptylu po 1 000 generacích **0,978 / 0,987**, žádný běh pod 0,1,
ocas B 0,24 / 0,25 %. **Nezkolabuje.**

**Pro srovnání MLE (ddof = 0, dělení n):** průměr rozptylu po 100 generacích
0,356 (teorie 0,99¹⁰⁰ = 0,366) — u tohoto odhadu se průměr **zmenšuje**.

---

## 1. Háček: kostely a zajíci (S01–S10)

### S01 — „This paragraph is about church towers. Who built them in medieval England, and how.“
Vstup v [Nat] Example 1: *„some started before 1360 — was typically accomplished
by a master mason and a small team of itinerant masons, supplemented by local
parish labourers, according to Poyntz Wright. But other authors reject this
model, suggesting instead that leading architects designed the parish church
towers based on early examples of Perpendicular.“* Dohledal jsem zdrojový
článek wikitext2: Wikipedia **„Somerset towers“** — *„distinctive, mostly
spireless Gothic church towers in the county of Somerset in south west
England“*, *„some 90 late medieval towers“*; odstavec pokračuje *„…Perpendicular
design and ornamentation developed for cathedrals“* [Wiki]. Kdo (mistr zednický
s týmem × architekti), jak (potulní zedníci + místní dělníci), kdy (před 1360,
pozdní středověk), kde (Somerset). ✅ Jen pozor: vstup je **útržek** začínající
uprostřed věty, ne celý odstavec — ve videu to nevadí, pokud se v obraze ukáže
doslovné znění.

### S02 — „Researchers gave text like this to a small AI model and asked it to keep writing.“
OPT-125m, doladěný na wikitext2; *„for each token sequence in the training set,
we ask the model to predict the next 64 tokens“*, pětinásobný beam search [Nat].
125 mil. parametrů je proti GPT-3 (175 mld.) ~1 400× méně. ✅

### S03 — „Then they trained a new model only on what the first one had written. Then another, only on what the second one wrote.“
Popisek příkladu: *„each new generation is trained on data produced by the
previous generation“* [Nat; Sup; Cur]. **Slovo „only“ ale nikde nestojí.**
Jazykový pokus běžel ve dvou režimech: (a) *„no original data retained“*,
(b) *„a random 10% of the original data points is sampled“* v každé generaci
[Nat]. **Ze kterého režimu je Example 1, článek, Supplementary ani preprint
neříká** (ověřeno ve všech třech). Rešerše tvrdila „z modelu bez původních
dat“ — to ve zdroji není. Navíc každá „nová“ generace je **dolaďování
předtrénovaného OPT-125m** (*„each of the training cycles starts from a
pre-trained model“*), ne model od nuly; na populární úrovni „trained a new
model“ projde. ⚠️ → `Then they trained a new model` / `on what the first one had written.` /
`Then another,` / `on what the second one wrote.`

### S04 — „Nine generations later, the same paragraph came out like this.“
Gen 0 (doladěný na skutečných datech) → Gen 9 = devět generací ✅
[Nat; Sup: Gen 0, 1, 3, 5, 7, 9]. Ale **odstavec se „nepřepsal“**: všechny
generace dostaly **týž vstup** a Gen 9 je to, co k němu dopsal devátý model.
„The same paragraph came out like this“ zní, jako by se odstavec sám postupně
proměnil. ⚠️ (drobnost) → `Nine generations later,` / `given the same paragraph,` /
`the model wrote this.`

### S05 — „Black-tailed jackrabbits … Yellow... and it breaks off, mid-word.“
Doslova: *„architecture. In addition to being home to some of the world's
largest populations of black @-@ tailed jackrabbits, white @-@ tailed
jackrabbits, blue @-@ tailed jackrabbits, red @-@ tailed jackrabbits,
yellow @-.“* [Nat] (`@-@` = spojovník ve wikitext2). Výčet ✅. Konec: text
končí na `yellow @-`, tedy uprostřed *yellow-tailed* ✅ — **jenže to není
příznak kolapsu**: pokračování má pevnou délku 64 tokenů a uprostřed věty
končí i Gen 0 (*„…perpendicular churches : those.“*) a Gen 1 (*„…Pope
Innocent.“*). „And it breaks off“ svádí divák vyložit jako „model se
zhroutil“. ⚠️ (drobnost) → `Yellow...` / `and there the excerpt stops, mid-word.`
— nebo řádek vypustit.

### S06 — „the first model wasn't much good either. It's tiny, and it got its churches wrong right from the start.“
Gen 0: *„St. John's Cathedral in London … the 18th @-@ century Church of Our
Lady of Guernsey, which dates from the late 19th century“* — sám sobě
protiřečí a utekl od středověku k „Perpendicular Revival“ [Nat]. ✅

### S07 — „Each generation learnt only from the one before, and every time, something went missing.“
„Only“ viz S03 ⚠️. „Something went missing“ je výklad; průměrná perplexita
roste s generacemi [Nat, obr. 1b, c]. Pozor, příklad sám není monotónní —
Gen 7 se vrací k *„architecture in England“* a *„Wright“* [Sup]; „každá
generace něco ztratila“ tedy platí pro rozdělení, ne pro tenhle jeden úryvek.
⚠️ → `Each generation learnt` / `from the one before,` (zbytek beze změny)

### S08 — „So why does a model forget what it once knew? And what does it forget first?“
Otázka, bez tvrzení. —

### S09 — „It doesn't go mad overnight. First, it quietly forgets the rare things.“
Definice 2.1: *„In early model collapse, the model begins losing information
about the tails of the distribution“* [Nat]. ✅

### S10 — „Statisticians call the rare things at the edges of a distribution ‚the tails‘. With all those jackrabbits, that's a coincidence.“
Termín ✅. Že jde o náhodu, sedí — autoři hru se slovy nikde nedělají. ✅

---

## 2. Slovník (S11–S17)

### S11 — „we ran a simple simulation of the same mechanism. Not the experiment from the paper.“
Mechanismus = statistická aproximační chyba, *„the primary type of error …
owing to the number of samples being finite“*; diskrétní případ s přesnou
aproximací rozebírá [Nat] („Discrete distributions with exact
approximation“). Naše simulace je přesně tenhle případ. ✅

### S12 — „Take ten thousand words. A few are common, most of them are rare. Write a hundred thousand words … using each word as often as it really turns up.“
[Sim]: V = 10 000, M = 100 000 ✅. „Most are rare“: 89,8 % slov má očekávaný
výskyt pod 10 na 100 000 slov ✅. „As often as it really turns up“ = podle
Zipfova zákona 1/r, což je **idealizace** skutečné angličtiny, ne naměřené
četnosti. ✅ (volitelně: `about as often as words` / `turn up in real language.`)

### S13 — „build a new word list from that text alone, and write the next text from it.“
Přesně algoritmus [Sim] (nové četnosti = relativní četnosti v textu). ✅

### S14 — „After a single generation, fourteen per cent of the vocabulary was gone. Every word that vanished was a rare one.“
[Sim]: **14,4 %** (13,5–15,4 % přes 400 opakování a dva seedy) ✅.
Nejčastější ztracené slovo bylo nejvýš na **834. místě** a čekalo se od něj
nanejvýš ~12 výskytů na 100 000 slov — tedy všechna ztracená slova patří
mezi ta, která se objeví méně než jednou na osm tisíc slov. ✅

### S15 — „Put together, the lost words made up only about two per cent of everything that had been written.“
Číslo ✅: původní pravděpodobnost ztracených slov **2,16 %** (2,0–2,3 %).
**Formulace je ale logicky nemožná:** ztracená slova jsou právě ta, která
v napsaném textu **nebyla ani jednou** — v „everything that had been written“
tvoří 0 %. 2 % je jejich podíl na **běžném textu** (v původním rozdělení).
⚠️ → `And here's why nobody would notice.` / `In ordinary text, the lost words` /
`add up to only about two per cent` / `of all the words used.`

### S16 — „once a word drops out of the data, it can't be passed on.“
V [Sim] má ztracené slovo nulovou četnost, tedy nulovou pravděpodobnost;
odpovídá *„probability of losing information … implying that the distribution
must converge to a delta function“* [Nat]. „In this simulation“ to správně
omezuje. ✅

### S17 — „A model only ever sees a sample, and a sample is never the full picture.“
Statistická aproximační chyba [Nat]. ✅

---

## 3. Gaussovka a paradox průměru (S18–S32)

### S18 — „The most famous shape in statistics, the bell curve.“
Hodnocení, obecně přijímané. ✅

### S19 — „Draw a hundred points … Work out the curve those points suggest … And again.“
Odpovídá modelu v Theorem 3.1 [Nat] (pevná velikost vzorku, fit gaussovkou)
i [Sim] (n = 100). ✅ **Pro generátor diagramů: odhad rozptylu musí být
nestranný (ddof = 1)**, jinak neplatí S24–S25.

### S20 — „Every time, the new curve comes out a little too wide, or a little too narrow. Pure chance.“
V jedné generaci se rozptyl zvětší ve 48 % případů [Sim, gen. 1: 47,9 / 48,6 %
běhů nad 1]. ✅ (Navíc se posune i střed — viz S26.)

### S21 — „After fifty generations, in a typical run, the rarest values at the edges were twenty-six times rarer“
**Číslo závisí na definici i na seedu** [Sim]:

- **B** — podíl hodnot dál než 3 původní σ **od aktuálního středu** křivky,
  mediánový běh: **26,3×** (seed 191), **20,7×** (seed 2026), teorie **~24×**.
  To měří, jak často model vyrobí něco stejně „neobvyklého“ jako dřív ocasy.
- **A** — podíl hodnot za **pevnými hranami** původního rozdělení (|x| > 3),
  medián přes běhy: jen **3,8× / 3,1×**, protože ujetá křivka „dosáhne“ na
  jednu z hran snáz. Průměr přes běhy dokonce **10× víc** než na začátku.

„26“ je jedno konkrétní losování z rozpětí 21–26. „The rarest values at the
edges“ si divák snadno vyloží jako A (hrany na místě, kde byly) — a tam je to
3–4×. ⚠️ → `After fifty generations,` / `in a typical run,` / `values far out from the middle` /
`had become over twenty times rarer.` — a **diagram musí ocasy vyznačit
od středu té křivky** (± 3 původní šířky), ne na pevném místě osy.

### S22 — „After a hundred generations, the spread of the curve was down to a little over a third“
Medián **rozptylu** 0,357 / 0,370 (teorie 0,363) — „a little over a third“ ✅
**pro rozptyl**. Jenže **šířka** křivky (směrodatná odchylka) je odmocnina:
medián **0,60 / 0,61**, tedy **tři pětiny**. Kdo uvidí v obraze křivku,
uvidí 60 %, ne třetinu. ⚠️ Rozhodnout **jednotně pro S22–S28**:

- **Varianta A (rozptyl, minimum změn):** S22 a S28 ponechat, opravit S24
  (viz níž), a v diagramu u S22/S28 kreslit **rozptyl** (sloupec/čára), ne
  šířku zvonu — nebo zvon s osou, kde je vidět, že jde o rozptyl.
- **Varianta B (šířka):** S22 → `After a hundred generations,` / `the typical curve was only` /
  `about three-fifths as wide.`; S28 → `nine runs out of ten` / `had shrunk to less than a tenth` /
  `of their starting width.` (88,6 / 89,0 %, teorie 89,0 %). Pak ale
  **neplatí S24** v podobě „průměr se nezmenšuje“ — průměrná šířka klesá
  (0,76–0,79 po 100 generacích, teorie c₄¹⁰⁰ = 0,777); místo toho by šlo říct,
  že **všechny běhy dohromady** tvoří křivku, která se nezužuje, ale
  **rozšiřuje** (rozptyl 1,97 / 2,07 po 100 generacích, teorie 1 + n/M = 2;
  [Cur]: *„the variance diverges linearly“*).

Doporučuju A — paradox S24–S30 stojí na rozptylu.

### S23 — „Now here's the strange part.“
Bez tvrzení. —

### S24 — „We ran the whole thing ten thousand times. And if you average all those runs, the spread doesn't shrink. On average, nothing happens at all.“
První část: průměr **rozptylu** přes 10 000 běhů po 100 generacích
**0,97 / 1,01** ✅ (teorie přesně 1). **„On average, nothing happens at all“
je ale nepravda**, a to podle téže věty, o kterou se S25 a S29 opírají:
Theorem 3.1 [Nat] tvrdí jako **první** závěr *„𝔼[W₂²(N(μₙ, Σₙ), D₀)] → ∞“*,
tedy že **průměrná vzdálenost od původního rozdělení roste nade všechny meze**
(*„the nth generation approximation diverge[s] arbitrarily far from the
original one“*). V [Sim]: střed v průměru ujíždí (medián |μ| 0,56 po 100
generacích), průměrná **šířka** klesá (0,76–0,79), rozptyl všech běhů
dohromady roste na ~2. Nemění se v průměru jen **rozptyl** (a střed). Navíc
v naší simulaci průměr rozptylu **přestane držet** u pozdějších generací
(500: 0,68 / 0,72; 1 000: **3,46 / 0,25** podle seedu) — běhy, které ho drží,
jsou tak vzácné, že se do 10 000 nevejdou (viz S27). ❌ → `We ran the whole thing` /
`ten thousand times.` / `And if you average the spread` / `across all those runs,` /
`it stays right where it started.`

### S25 — „That isn't a quirk of our simulation. For this kind of repeated sampling, it's mathematically guaranteed. And yet almost every single run is collapsing.“
Pro gaussovku s **nestranným** odhadem rozptylu platí E[Σₙ | Σₙ₋₁] = Σₙ₋₁:
[Sup] *„Qₙ is a generalized χ² random variable … with E[Qₙ | Σₙ₋₁] = 1“*;
[MAD] rov. (2) *„E[Σₜ | Σₜ₋₁] = λΣₜ₋₁“*, při λ = 1 martingal. Shumailov
v Theorem 3.1 výslovně používá *„unbiased sample mean and variance
estimators“*. Garantované je to **jen pro rozptyl a jen pro nestranný
odhad** — s MLE průměr klesá (0,99¹⁰⁰ = 0,366; [Sim] 0,356). „This kind of
repeated sampling“ to dostatečně omezuje. „Almost every run collapsing“:
po 1 000 generacích má 98,6–98,8 % běhů rozptyl pod startovní hodnotou a
95,5–96,1 % pod desetinou [Sim]; limitně skoro jistě [Nat]. ✅

### S26 — „Run by run, the curves get narrower. And each one drifts somewhere else.“
Medián |μ| 0,44 → 0,56 → 0,80 (gen. 50 / 100 / 1 000) [Sim]; [MAD]: *„µt is
a Gaussian random walk that will tend to drift from µ0 over time“*. ✅

### S27 — „The average holds steady because a handful of runs blow up enormously wide, and they balance out all the ones that are shrinking.“
Jako matematický mechanismus ✅: rozptyl je martingal, medián padá, takže
střední hodnotu drží pravý ocas běhů. [Sim]: po 100 generacích má rozptyl
nad 1 celá **čtvrtina** běhů (23 / 25 %), maximum 104 / 49; po 1 000
generacích už jen 1,2–1,4 %, maximum **30 230 / 547**. Pozor pro diagram:
**empirický průměr z 10 000 běhů po 1 000 generacích nedrží** (3,46 nebo
0,25 podle seedu) — běhy, které by ho vyvážily, mají pravděpodobnost řádu
10⁻⁶. Kreslit průměr jen do ~200 generací, nebo teoretickou čáru 1. ✅

### S28 — „After a thousand generations, ninety-six runs out of a hundred had shrunk below a tenth of the spread they started with.“
Rozptyl < 0,1: **95,5 / 96,1 %** (teorie 95,9 %) ✅. Pro šířku (sd < 0,1)
by to bylo 88,6 / 89,0 % — viz S22, varianta B.

### S29 — „For this simple model, mathematicians have proved where it ends. With probability one, the spread goes to zero. Every run becomes a single, narrow spike. Just a different spike each time.“
Theorem 3.1 [Nat] / 3.2 [Sup]: *„Σₙ → 0 a.s. as n → ∞“*, *„collapses to be
zero variance … with probability 1“* ✅. **Předpoklady:** gaussovka fitovaná
nestrannými odhady, **pevná velikost vzorku**, každá generace jen z dat
předchozí (β = γ = 0), původní data libovolná s nenulovým rozptylem.
„For this simple model“ to správně vymezuje — **netýká se to „AI modelů“
obecně** a S41 to zopakuje ✅.
„Mathematicians“: důkaz v [Sup] je *„heavily based on Alemohammad et al. [17],
and is repeated here only for completeness“*; [MAD] (Proposition, příloha A,
Doobova věta o martingalech) jsou autoři z informatiky a elektrotechniky,
Nature podepsali informatici a jeden aplikovaný matematik (Z. Shumaylov,
DAMTP Cambridge). Nepravda to není, ale „researchers“ je přesnější a
nezamlčí, že výsledek pochází od dvou týmů. „A different spike each time“:
věta to výslovně neříká, plyne z toho, že střed je martingal s konečným
součtem přírůstků (skoro jistě konverguje k náhodné limitě); [Sim] medián
|μ| se ustálí na 0,80–0,82. ✅ ⚠️ (jen slovo) → `For this simple model,` /
`researchers have proved` / `where it ends.` (zbytek beze změny)

### S30 — „So the average isn't lying, exactly. It's describing a world that none of the runs end up in.“
Průměr rozptylu = 1, limita každého běhu = 0 skoro jistě. ✅

### S31 — „Each generation looks almost exactly like the last. Each step is tiny, and could go either way.“
Krok šířky má sd ~7 % (rozptyl ~14 %), nahoru v 48 % případů [Sim]. ✅

### S32 — „But the steps don't cancel out. They add up. And the edges go first.“
V logaritmu má procházka záporný drift (−0,0101 na krok), takže se kroky
nevyruší; ocasy první — early collapse [Nat]. ✅

---

## 4. Děje se to? (S33–S42)

### S33 — „So that's the mechanism. The real question is whether this loop is actually happening.“
Bez tvrzení. —

### S34 — „AI companies train their models on huge snapshots of the web. And the web is filling up with text written by AI.“
GPT-3: *„Common Crawl (filtered) 410 billion [tokens], 60 %“* z *„41 shards
of monthly CommonCrawl covering 2016 to 2019“* [GPT3]; Graphite: Common Crawl
*„is a key data source for training large language models“* [G26]. Druhá
věta viz S35–S36. ✅

### S35 — „One analysis took forty-three thousand English articles from one of those public web archives. In November 2024, for the first time, AI-written articles outnumbered human ones.“
Věta přesně odpovídá **[G25]** (43k URL z Common Crawl, detektor Surfer,
*„in November 2024, the quantity of AI-generated articles … surpassed the
quantity of human-written articles“*). **Jenže [G25] je na vlastní stránce
označená jako překonaná:** *„This study has been superseded by AI Now Writes
as Many Online Articles as Humans … We recommend reading the new version.“*
Nová studie [G26] (55,4k článků z Common Crawl do 3/2026, průměr tří
detektorů Pangram, Copyleaks, GPTZero) dává po čtvrtletích (staženo z jejich
tabulky): 2024-Q4 **47,0 %**, 2025-Q1 **49,6 %**, Q2 44,6 %, Q3 49,2 %,
**2025-Q4 50,9 %** (poprvé nad polovinou), 2026-Q1 49,9 %. **Listopad 2024
jako „poprvé převážily“ podle doporučené verze neplatí.** Common Crawl jako
„one of those public web archives“ ✅. ❌ → `One analysis took fifty-five thousand` /
`English articles` / `from one of those public web archives.` /
`By 2025, about half of all new articles` / `were mostly written by AI.`

### S36 — „But it isn't climbing anymore. Since 2024, it's been hovering around half. And the detector behind it also flags some human writing“
Stagnace ✅ v obou studiích — ale **od kdy**: [G25] *„plateaued since May 2024“*,
[G26] *„since Q1 2025 the percentage … has plateaued at roughly 50%“*; v nových
datech je rok 2024 37 → 47 %, tedy **ještě roste**. „Since 2024“ podle
doporučené verze ❌. Detektor: v [G25] Surfer s **4,2 %** falešně
pozitivních; v [G26] tři detektory s **1,4–1,8 %** — „flags some human
writing“ platí pro oba ✅. ❌ → `But it isn't climbing anymore.` / `For more than a year,` /
`it's been hovering around half.` / `And AI detectors sometimes flag` /
`human writing too,` / `so treat the exact number with care.`

### S37 — „You may have heard a bigger number. Ninety per cent of everything online would be AI-generated by 2026.“
Originál [E22]: *„Experts estimate that as much as 90 % of online content
may be synthetically generated by 2026.“* Scénář vypouští obě výhrady
(*as much as*, *may*) a dělá z odhadu „horní hranice, možná“ jistou
předpověď. Když se tvrzení vzápětí vyvrací, mělo by se citovat v té slabší
podobě, ve které stálo. ⚠️ → `You may have heard a bigger number.` /
`Up to ninety per cent of online content` / `could be AI-generated by 2026.`

### S38 — „That came from a 2022 report by Europol, the EU's police agency. Its source was a footnote pointing to a book.“
[E22] str. 5, pozn. 4: *„Schick, Nina, Deepfakes: The Coming Infocalypse:
What You Urgently Need To Know, Twelve, Hachette UK, 2020.“* PDF vytvořené
26. 4. 2022, Europol Innovation Lab. „EU's police agency“ je běžná zkratka
pro *European Union Agency for Law Enforcement Cooperation* (exekutivní
pravomoci nemá, ale jako popis stačí). ✅

### S39 — „In the 2024 version of the report, the sentence is gone. Quietly deleted. And it's 2026 now.“
Porovnal jsem obě PDF (diff textu): v [E24] věta i poznámka o Schick chybí,
poznámky se přečíslovaly (CBS News je teď č. 4) ✅. **„Quietly“ ale úplně
fér není:** tiráž [E24] uvádí *„This version published in January 2024
replaces the previous one. Updates were made in the chapter Understanding
deepfakes.“* (nové ISBN a DOI). **Co** se změnilo, neříká — ale že se
kapitola změnila, oznamuje. Dokument se dál cituje jako *„Europol (2022)“*.
⚠️ → `In a revised version from 2024,` / `the sentence is gone.` /
`The report only says` / `that the chapter was updated.` / `And it's 2026 now.`

### S40 — „Nobody has documented a commercial AI model getting worse because of AI text on the web.“
Tvrzení o neexistenci se doložit nedá. Rešerše žádný případ nenašla;
[Sch] (abstrakt) píše, že katastrofické scénáře *„rely on assumptions and
conditions that poorly match real-world conditions“*. Složení tréninkových
dat komerčních modelů navíc není veřejné, takže „nikdo nezdokumentoval“
je pravda i proto, že to **ani nejde ověřit zvenčí**. Formulovat jako
výsledek našeho hledání. ⚠️ → `Here's another thing worth knowing.` /
`We couldn't find a single documented case` / `of a commercial AI model` /
`getting worse because of AI text` / `on the web.`

### S41 — „the experiment from the start of this video was small. A tiny model, retrained nine times. The full collapse to a single spike was shown in simpler mathematical models.“
OPT-125m, generace 1–9 [Nat; Sup] ✅. Úplný kolaps: Theorem 3.1 (gaussovka),
diskrétní případ, a v [Cur] GMM *„a point estimate of the distribution with
very little variance“* v iteraci 2 000; u LLM *„complete collapse may or may
not occur“* [Nat]. ✅

### S42 — „So model collapse is real as a mechanism. Whether it's happening to the AI you use today is still an open question.“
[Nat] + [Ger] + [Sch]: mechanismus nikdo nezpochybňuje, praktický dopad je
sporný. ✅

---

## 5. Phi-4 (S43–S50)

### S43 — „Except that some AI companies do the opposite.“
Microsoft (Phi-4, *„strategically incorporates synthetic data throughout the
training process“* [Phi4]) a Meta (Llama 3: *„Synthetic data generation …
execution feedback“*, *„sampling synthetic data from the latest models“* [L3],
post-training). Množné číslo ✅.

### S44 — „In December 2024, Microsoft released a model called Phi-4. Forty per cent of the text it was trained on had been written by other AI models.“
Report 12. 12. 2024 [Phi4], oznámení *„Today we are introducing Phi-4“*
12. 12. 2024 [MSb] ✅. Tab. 5: **Synthetic 40 %** tréninkových tokenů
předtréninku ✅. Dvě poznámky, obě scénáři spíš nahrávají: (1) je to **dolní
mez** — *„Web rewrites is a sub-category of synthetic data“* (dalších 15 %)
a kód (20 %) je *„mixture of synthetic and raw code“*, takže syntetických je
**přes 55 %**; (2) počítá se v **tokenech včetně opakování** — unikátně je
syntetických 290 mld. ze ~3,3 bil. (~9 %), každý se prošel 13,8×. „Other AI
models“: report jmenuje jako učitele GPT-4o (*„its teacher GPT-4o“*); který
model psal předtréninková data, kap. 2.2 výslovně neuvádí. ✅

### S45 — „On purpose. And it worked. In their tests, extra passes through the AI-written text did better than adding fresh text from the web.“
[Phi4] kap. 3.1: *„Prioritizing more epochs over our synthetic data led to
better performance with respect to adding fresh web tokens“*; obr. 2:
menší modely, fáze 2 předtréninku, 4 vs 12 epoch syntetických dat při
stejném rozpočtu tokenů, měřeno MMLU (5-shot): *„the 12 epoch models perform
better than those that have seen more unique web tokens.“* ✅ Phi-4
*„achieves strong performance … especially on reasoning-focused benchmarks“*
✅. (Téže kapitole patří i druhé zjištění, které nese S48: *„Models trained
only with synthetic data underperformed on the knowledge-heavy benchmarks and
demonstrated increased hallucinations.“*)

### S46 — „So AI can learn from AI. That isn't the problem.“
Závěr z S44–S45. ✅

### S47 — „It doesn't mean forty per cent is a safe number for everyone. It worked because of how that text was made.“
Report připisuje výsledek kvalitě dat (*„centrally focused on data
quality“*). ✅

### S48 — „It was written by a stronger model than the one being trained. It was filtered and checked. It started from human material. And the human data never left the mix.“
- Silnější model: GPT-4o je *„its teacher“*; ironie, kterou by šlo i využít:
  hotový Phi-4 učitele **předčil** v GPQA a MATH (*„phi-4 significantly
  exceeds its teacher GPT-4o“*). V době generování dat platí. ✅
- Filtrováno a kontrolováno: *„two-stage filtering process“* semínek,
  *„plurality-based technique“*, *„Self-revision“*, *„The synthetic code data
  is validated through execution loops and tests“*, u instruction reversal
  *„Only data with high fidelity … are retained“*. ✅
- Z lidského materiálu: *„Excerpts and snippets are extracted from web pages,
  books, and code repositories“*; *„clean and correct natural data [are]
  absolutely crucial for seeding synthetic data“*. ✅
- Lidská data zůstala: web 15 %, nakoupené zdroje 10 %, část kódu (tab. 5). ✅

### S49 — „Compare that with the experiment at the start. There, every generation learnt only from the one before. Nothing was checked, and the original was thrown away.“
„Nothing was checked“ ✅ (filtr v pokusu není). „The original was thrown
away“ platí jen pro režim (a); **příklad ze začátku může být i z režimu
s 10 % původních dat** — článek to neříká (viz S03). ⚠️ → `Compare that with the loop` /
`in the Nature paper.` / `There, each generation learnt` / `from the one before.` /
`Nothing was checked,` / `and in its harshest version,` / `the original was thrown away.`

### S50 — „And that last part turns out to matter most.“
Výklad, opřený o [Ger] (S51–S52) a [Nat] (10 % původních dat → *„only minor
degradation“*). ✅

---

## 6. Hromadění a závěr (S51–S59)

### S51 — „In 2024, another team ran the loop again with one change. Instead of replacing the old data with the new, they kept everything, and kept adding.“
[Ger] v1 1. 4. 2024 (Stanford a další). *„those studies largely assumed that
new data replace old data … we ask: what effect does accumulating data have“*;
*„accumulating the successive generations of synthetic data alongside the
original real data“*. Smyčku nepouštěli s OPT jako Shumailov, ale s modely
předtrénovanými **od nuly** na TinyStories — „ran the loop again“ na
populární úrovni projde. ✅

### S52 — „When the data was replaced, the errors kept growing … When it piled up, the errors levelled off. In their maths, the error could never even double.“
Tab. 2 [Ger], GPT-2 9M: nahrazování 1,82 → 2,39 → 2,91 (a při teplotě 0,3 až
9,85), hromadění 1,82 → 1,74 ✅. Teorie: *„E_test^Accum(ŵₙ) = σ²d/(T−d−1) ·
Σ 1/i² ≤ σ²d/(T−d−1) × π²/6“* proti *„E_test^Replace = σ²d/(T−d−1) × n“*.
Člen pro n = 1 je chyba modelu z původních dat, takže strop je **1,645×
chyba první generace** — „never even double“ ✅. Předpoklady: **lineární
regrese** (ridgeless), izotropní vstupy, T ≥ d + 2 vzorků přidaných v každé
iteraci, stejný šum; „test error“ = nadbytečná kvadratická chyba. „In their
maths“ to omezuje dost. ✅

### S53 — „Our little simulation agrees. Keep just ten fresh values in every hundred, and the curve still hasn't collapsed after a thousand generations.“
[Sim]: medián rozptylu po 1 000 generacích **0,98 / 0,99**, žádný běh pod
0,1, ocasy zachované (0,24–0,25 % proti 0,27 %). ✅ Pozn.: „fresh“ = nové
vzorky z původního rozdělení v každé generaci (smyčka s čerstvými daty
à la [MAD]) — to je jiný mechanismus než hromadění v [Ger] i než
Shumailovových 10 % převzorkovaných z **pevné** původní sady. „Agrees“
ve smyslu „skutečná data ve směsi kolaps zastaví“ obstojí.

### S54 — „Some researchers say most of it can be, if it's filtered. One theoretical paper argues that in some settings, even one per cent can hurt.“
První věta: [Phi4] — syntetických dat přes 55 % tokenů, varianty s 75 %
syntetických *„marginally better“* (tab. 4), model trénovaný *„solely on
synthetic data“* zlepšil většinu benchmarků kromě znalostních (tab. 3);
[Feng]: *„verifiers, even imperfect ones, can indeed be harnessed to prevent
model collapse“*. ✅ Druhá věta: [Doh] *„even the smallest fraction of
synthetic data (e.g., as little as 1% of the total training dataset) can
still lead to model collapse: larger and larger training sets do not enhance
performance“*, v *„supervised regression setting“* ✅. Poznámka: „hurt“ tam
znamená, že **další data přestanou pomáhat** (zlom škálovacího zákona),
ne nutně že se model zhorší — „can hurt“ to unese.

### S55 — „But on one thing they agree. Losing the original human data is what lets the edges disappear.“
Shoda je na tom, že **nahrazení** původních dat čistě syntetickými vede
ke kolapsu ([Nat], [Ger], [MAD], [Doh]). Formulace „is what lets…“ ale
naznačuje, že ztráta původních dat je **ta** příčina — přitom [MAD] píše, že
pevná sada skutečných dat kolaps jen **zpomalí** (*„without enough fresh real
data in each generation … are doomed“*), a [Doh] (S54) tvrdí škodu i při
zachovaných datech. Podmínková věta platí u všech. ⚠️ → `But on one thing they agree.` /
`Throw away the original human data,` / `and the edges disappear.`

### S56 — „The authors of the Nature paper point out that rare events are often the ones that matter to marginalised groups.“
[Nat] Discussion: *„Preserving the ability of LLMs to model low-probability
events is essential to the fairness of their predictions: such events are
often relevant to marginalized groups.“* Parafráze věrná, „matter to“ ≈
„relevant to“. ✅

### S57 — „AI-written text won't go away on its own. If the human part is going to last, someone has to keep it, and keep track of where it came from.“
[Nat]: *„we need to make sure that access to the original data source is
preserved“*; *„raises questions about the provenance of content …
community-wide coordination“*. ✅ (výklad)

### S58 — závěrečná otázka; S59 — otázka do komentářů
Bez tvrzení. —

---

## 7. Výslovnost (Kokoro)

Homografy typu *read/read*, *live/live*, *lead*, *close*, *wound*, *tear*,
*present*, *record*, *content*, *minute* ve scénáři **nejsou** (prohledáno
`grep -w`). Hlídat jen výslovnost, ne homografy: *Phi-4* (Microsoft „fy“,
espeak může říct „fee“) → `pronounce`; *Europol*; *jackrabbits*; *EU's*;
letopočty 2022, 2024, 2026 do `pronounce`. Při návrzích výš přibývá jen
*fifty-five thousand* (slovem, ne číslicí) a *2025*.

---

## Souhrn nálezů

**38 ✅, 13 ⚠️, 3 ❌**, 5 scén bez tvrzení (S08, S23, S33, S58, S59).

**Neprošlo (❌):**

| scéna | problém | navržené znění |
|---|---|---|
| **S24** | „On average, nothing happens at all“ protiřečí Theorem 3.1, na který se S25/S29 odvolávají: průměrná vzdálenost od originálu **roste do nekonečna**, střed ujíždí, průměrná šířka klesá. Nemění se jen průměr **rozptylu** (nestranný odhad). V naší simulaci průměr po 500–1 000 generacích nedrží (0,25–3,46). | `We ran the whole thing` / `ten thousand times.` / `And if you average the spread` / `across all those runs,` / `it stays right where it started.` |
| **S35** | Graphite 2025 je **autory označená za překonanou**; nová studie (55,4k článků, tři detektory) má rok 2024 pod polovinou (Q4 47 %) a poprvé nad polovinou až **Q4 2025**. Listopad 2024 tedy neplatí. | `One analysis took fifty-five thousand` / `English articles` / `from one of those public web archives.` / `By 2025, about half of all new articles` / `were mostly written by AI.` |
| **S36** | Podle nové studie stagnace od **Q1 2025**, ne od 2024 (2024: 37 → 47 %). | `But it isn't climbing anymore.` / `For more than a year,` / `it's been hovering around half.` / `And AI detectors sometimes flag` / `human writing too,` / `so treat the exact number with care.` |

**Upravit (⚠️):**

| scéna | problém | navržené znění |
|---|---|---|
| **S03** | „Only“ ve zdroji není; ze kterého režimu (0 % / 10 % původních dat) je příklad, článek neříká. | `Then they trained a new model` / `on what the first one had written.` / `Then another,` / `on what the second one wrote.` |
| **S04** | Odstavec se nepřepisoval — devátý model dopsal pokračování ke stejnému vstupu. | `Nine generations later,` / `given the same paragraph,` / `the model wrote this.` |
| **S05** | Useknutí je pevná délka 64 tokenů (končí tak i Gen 0 a 1), ne příznak kolapsu. | `Yellow...` / `and there the excerpt stops, mid-word.` (nebo vypustit) |
| **S07** | „Only“ jako S03. | `Each generation learnt` / `from the one before,` |
| **S15** | Ztracená slova v napsaném textu nebyla vůbec; 2 % je jejich podíl na běžném textu. | `In ordinary text, the lost words` / `add up to only about two per cent` / `of all the words used.` |
| **S21** | 26× je jedno losování (seedy dávají 21–26, teorie ~24) a platí jen pro ocasy měřené od **středu křivky**; za pevnými hranami je to jen 3–4×. | `After fifty generations,` / `in a typical run,` / `values far out from the middle` / `had become over twenty times rarer.` + ocasy v diagramu od středu křivky |
| **S22** | „Třetina“ je **rozptyl**; šířka křivky je 3/5. Rozhodnout jednotně pro S22–S28 (doporučeno: rozptyl, diagram kreslí rozptyl). | ponechat (var. A), nebo `the typical curve was only` / `about three-fifths as wide.` (var. B, pak S28 „nine runs out of ten … starting width“ a S24 jinak) |
| **S29** | Důkaz stojí na Alemohammadovi a kol. (informatici/inženýři); „mathematicians“ přesné není. | `For this simple model,` / `researchers have proved` / `where it ends.` |
| **S37** | Europol psal „as much as 90 % … may be“, ne „would be“. | `Up to ninety per cent of online content` / `could be AI-generated by 2026.` |
| **S39** | Nová verze má v tiráži poznámku „Updates were made in the chapter Understanding deepfakes“ — „quietly“ přestřeluje. | `In a revised version from 2024,` / `the sentence is gone.` / `The report only says` / `that the chapter was updated.` |
| **S40** | Neexistenci nejde doložit; formulovat jako výsledek hledání. | `We couldn't find a single documented case` / `of a commercial AI model` / `getting worse because of AI text` / `on the web.` |
| **S49** | „The original was thrown away“ jen v jednom ze dvou režimů; u příkladu nevíme. | `Compare that with the loop` / `in the Nature paper.` / `There, each generation learnt` / `from the one before.` / `Nothing was checked,` / `and in its harshest version,` / `the original was thrown away.` |
| **S55** | „Is what lets“ dělá ze ztráty dat jedinou příčinu; MAD i Dohmatob ukazují škodu i se zachovanými daty. | `Throw away the original human data,` / `and the edges disappear.` |

**Volitelná zpřesnění (✅):** S12 Zipf je idealizace („as it really turns
up“ → `about as often as words` / `turn up in real language.`); S44 40 % je
dolní mez (s přepisy webu přes 55 %) a počítá se v tokenech s opakováním;
S48 Phi-4 nakonec svého učitele GPT-4o v MATH a GPQA předčil; S27 a S24
diagram: průměr rozptylu kreslit jen do ~200 generací nebo teoreticky;
**generátor diagramů musí používat ddof = 1**.
