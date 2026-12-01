# Fact check — 175 What Does Your Body Actually Do With Alcohol?

Ověřováno 2026-11-27 nad scénářem v0.3 (86 scén). Opravy jsou ve v0.4,
čísla scén se nezměnila.

> **Úroveň dokladu:** jsou tu tři vrstvy a liší se tím, jak moc se dá
> spolehnout.
> 1. **Vlastní ověření webem** (✅🔎): nejrizikovější čísla, tedy
>    absolutní riziko (NCI), čínská studie (Millwood 2019) a rozšíření
>    ALDH2*2 (Brooks 2009).
> 2. **Dvě věcné kontroly uživatele** (`zpetna vazba 0.2.txt`,
>    `zpetna vazba 0.3.txt`, ChatGPT s citovanými zdroji NIAAA, NCI,
>    IARC, PMC) (✅ZV): tady jsem znovu nehledal. Odkazy ze zpětné
>    vazby beru jako vodítko, ne jako doklad, který jsem sám přečetl.
> 3. **Výpočet** (✅🧮).
>
> Je to zdravotní téma, takže každé číslo ve videu je buď ověřené,
> nebo formulované jako orientační („rule of thumb“, „up to“, „about“).

## Výpočty

| scéna | tvrzení | výpočet | závěr |
|---|---|---|---|
| S03 | „one in twelve“ | 8 % ≈ 1/12 = 8,3 % | ✅🧮 |
| S10 | sklenice piva (S09, po draftu místo pinty) ≈ 18 g ethanolu | 0,5 l × 4,5 % × 0,789 g/ml = **17,8 g**; britská pinta 568 ml × 4 % = 17,9 g | ✅🧮 („about“; u silnějšího piva víc) |
| S29 | 1 britská jednotka = 8 g | definice NHS (10 ml čistého alkoholu × 0,789) | ✅🧮 |
| S34 | 60 g ≈ „three and a half glasses of beer“ (po draftu místo pint) | 60 / 17,8 = **3,4 sklenice** téže sklenice z S09–S10 | ✅🧮 „about“ unese |
| S69 | „looked at the genes of many of them“ | 161 498 / 512 715 = **31,5 %** | ✅🧮 „many“, ne „all“ |

## Tvrzení

| scéna | tvrzení | zdroj | závěr |
|---|---|---|---|
| S01–S02 | zčervenání, bušení srdce, nevolnost po malém množství | Brooks et al., *PLoS Med* 2009, doi 10.1371/journal.pmed.1000050 | ✅🔎 |
| S03 | ~8 % světa nese ALDH2*2 (~540 mil.) | Brooks 2009, tisková zpráva NIH; 540 mil. zatím jen ze sekundárního zpravodajství | ✅🔎 ⚠️ v0.3 už **gen** → **variant genu** (ALDH2 má každý) |
| S04 | „up to a third“ v částech východní Asie, v Evropě vzácné | Brooks 2009: „about a third of East Asians“ zčervenává | ✅🔎 „in parts of“ je opatrnější, než zdroj žádá |
| S05 | červená je reakce (cév) na acetaldehyd | ZV 0.1 | ✅ZV v0.2: „visible reaction“, ne „chemical you can see“ |
| S11 | ~pětina se vstřebá v žaludku, zbytek v tenkém střevě | ZV 0.3: 20–25 % / 75–80 % (NCBI) | ✅ZV |
| S12–S13 | rozptýlí se do vody tkání; prochází placentou | ZV 0.1, 0.2 | ✅ZV v0.2: „The placenta doesn't keep it out“ |
| S14–S15 | zesiluje GABA, tlumí glutamát | ZV 0.2 („správně zjednodušené“) | ✅ZV |
| S16 | >90 % se oxiduje, téměř vše v játrech | ZV 0.3 (NCBI) | ✅ZV |
| S17–S18 | tělo nemá zásobu ethanolu, játra ho zpracovávají, jak přichází | ZV 0.1 | ✅ZV v0.2 bez „takes priority“ |
| S19 | ADH odebere ethanolu dva vodíky → acetaldehyd | chemie: CH₃CH₂OH → CH₃CHO + 2 H (hydrid na NAD⁺, proton) | ✅ |
| S20 | acetaldehyd je „far more toxic“ | ZV 0.3: ethanol je sám toxický a karcinogenní, srovnání je široké | ⚠️ → **opraveno** na *far more reactive and damaging to cells* |
| S21 | váže se na proteiny a DNA (adukty) | NIAAA přes ZV 0.3 | ✅ZV |
| S22 | ALDH → acetát, příbuzný kyseliny octové | ZV 0.1 (acetát = konjugovaná zásada) | ✅ZV v0.2 |
| S23 | acetát se převážně mimo játra mění na CO₂ a vodu | NIAAA přes ZV 0.2 | ✅ZV |
| S26–S27 | jedna kopie ALDH2*2 = zlomek aktivity, dvě skoro nic | ZV 0.3: heterozygot ~25–40 %, homozygot ~1–4 % (PMC) | ✅ZV |
| S29 | ~1 jednotka za hodinu je orientační, rychlost se liší | NHS; ZV 0.1 | ✅ZV v0.2 jako „rule of thumb“ |
| S30 | káva, sprcha, voda nezrychlí odbourávání | rychlost určuje enzymová kapacita (ZV 0.1: omezené kapacitou enzymů) | ✅ |
| S31–S33 | NADH roste, oxidace tuků se tlumí, tuk se hromadí | ZV 0.2 (PubMed) | ✅ZV v0.3: „slows down“, ne „stops“ |
| S34 | steatóza u >9 z 10 při >60 g/den aspoň dva týdny | ZV 0.2 (doi.org, přehled) | ✅ZV v0.3 doplněny dva týdny |
| S35 | vratná za týdny abstinence | ZV 0.3: 4–6 týdnů | ✅ZV |
| S36 | zánět → jizvení (fibróza) → rozsáhlé = cirhóza, může být trvalá | ZV 0.2 | ✅ZV v0.3 |
| S39 | alkohol tlumí vazopresin | ZV 0.1 (NIAAA *Hangovers*) | ✅ZV |
| S42 | kocovina vrcholí, když se hladina blíží nule | ZV 0.3: konsenzuální přehled (PMC) | ⚠️ → **opraveno** z „has dropped back to zero“ na *approaches zero* |
| S43 | markery dehydratace s tíží kocoviny spolehlivě nekorelují; dehydratace podíl má | ZV 0.2: přehled 2024 | ✅ZV v0.3 |
| S45 | po pití rostou zánětlivé signály (IL-6, TNF-α, CRP) | ZV 0.3: v zásadě správně, korelace s tíží nekonzistentní | ✅ZV ponecháno, S44 říká *nobody knows exactly* |
| S46 | vyšší dávka zrychlí usnutí, druhá půlka noci je rozbitá | ZV 0.2: systematický přehled 27 studií | ✅ZV v0.3 |
| S47 | žádný lék s přesvědčivými důkazy | ZV 0.2 | ✅ZV |
| S49 | IARC: alkoholické nápoje skupina 1 | IARC přes ZV 0.2 | ✅ZV |
| S50 | táž skupina: kouření tabáku, zpracované maso, sluneční záření | ZV 0.2 | ✅ZV v0.3: *smoking*, *solar radiation* |
| S51 | skupina vyjadřuje sílu důkazu, ne velikost rizika | ZV 0.2 | ✅ZV |
| S52 | sedm lokalizací: ústa, hltan, hrtan, jícen, játra, kolorektum, prs u žen | IARC přes ZV 0.2; NCI uvádí stejné | ✅ZV |
| S53–S54 | acetaldehyd, estrogen, reaktivní formy kyslíku | IARC přes ZV 0.2 | ✅ZV |
| S55 | IARC řadí do skupiny 1 ethanol v nápojích i acetaldehyd z pití | zdroj uživatele; IARC sv. 100E | ✅ |
| S58 | nositelé ALDH2*2, kteří pijí (hlavně hodně), mají několikanásobné riziko rakoviny jícnu proti pijákům bez varianty | Brooks 2009; NCI; CKB přes ZV 0.2 (u nepijících zvýšení není) | ✅🔎 v0.3 „especially heavily“ |
| S62–S65 | observační studie: mírní pijáci mají méně infarktů a mrtvic; mezi abstinenty jsou *sick quitters* | obecně (Shaper 1988), ZV 0.2 | ✅ |
| S69–S71 | CKB: 512 715 dospělých, 161 498 genotypováno na **ALDH2-rs671 a ADH1B-rs1229984**, sledováno ~10 let | Millwood et al., *Lancet* 2019, pubmed 30955975 | ✅🔎 v0.3 dvě varianty |
| S70 | u mužů geny předpovídají spotřebu; u žen ne (málo pijí) | Millwood 2019 | ✅🔎 proto scénář mluví jen o mužích |
| S73 | riziko mrtvice roste s geneticky předpovězenou spotřebou plynule, bez ochranného důlku | Millwood 2019: RR na 280 g/týden 1,27 ischemická, 1,58 krvácivá | ✅🔎 |
| S74 | u infarktu výsledek neprůkazný | Millwood 2019: RR 0,96 (0,78–1,18) | ✅🔎 |
| S75 | geny pomohly vyřešit otázku, se kterou si běžné studie neporadily | plyne z S65 (*reverse causation and confounding*, Millwood) | ✅ v0.4 „struggled to answer“ |
| S78–S79 | ženy: ~17 ze 100 (<1 nápoj týdně), 19 ze 100 (1 denně) dostane rakovinu spojenou s alkoholem; australská data přepočtená na US drink | NCI fact sheet (rev. 2. 5. 2025): *„Using data from Australia, recalculated using US standard drinks… among 100 women who have less than one drink per week, about 17 will develop an alcohol-related cancer… one drink a day, 19“* | ✅🔎 NCI neříká „lifetime“, scénář taky ne. Při dvou drincích ~22. Muži 10 / 11 / 13 |
| S80–S81 | žádná úroveň pití není prokázaná jako bez rizika (rakovina) | WHO, IARC přes ZV 0.2 | ✅ZV v0.3 |
| S82 | alkohol se za pár minut dostane skoro všude | S12 | ✅ v0.3 „almost“ |

## Opravy ve v0.4

| scéna | v0.3 | v0.4 | proč |
|---|---|---|---|
| S20 | *far more toxic* | *far more reactive and damaging to cells* | ethanol je toxický sám |
| S42 | *has dropped back to zero* | *approaches zero* | vrchol je, když se hladina blíží nule |
| S70 | *Men who carry them* | *Men with these variants* | „them“ znělo, jako by šlo o nositele obou zároveň |
| S75 | *couldn't* | *helped settle a question that ordinary studies struggled to answer* | méně absolutní; „settle“, aby se dvakrát neopakovalo „answer“ |
| S78 | *who have less than one drink a week* | *who consume less than one drink per week* | jde o množství |
| S83 | *more toxic than what you drank* | *more damaging than what you drank* | v souladu se S20 |

## Po poslechu draftu (2026-11-30)

| scéna | nové znění | ověření |
|---|---|---|
| S86 | *Did you know that there's no healthy amount of alcohol, and that it's a Group 1 carcinogen?* | „no healthy amount“ = S80–S81 (žádná úroveň bez rizika u rakoviny; WHO 2023 „no safe level“). „Group 1“ = S49–S50 (IARC, nápoje s alkoholem i ethanol v nich). Otázka zadaná uživatelem |
