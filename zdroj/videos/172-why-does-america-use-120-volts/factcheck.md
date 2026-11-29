# Fact check — 172 Why Does America Use 120 Volts?

Ověřováno 2026-11-24 nad scénářem v0.2 (75 scén). Opravy jsou ve v0.3, čísla
scén se nezměnila. Výpočty jsou přepočítané, ne převzaté.

## Výpočty

| scéna | tvrzení | výpočet | závěr |
|---|---|---|---|
| S01–S02 | 1 l studené vody za ~2 min (3 kW), v USA asi dvakrát déle | 1 kg × 4 186 J/kg·K × 90 K = 377 kJ; /3 000 W = 126 s, s účinností ~90 % ≈ 2,3 min; /1 500 W = 4,2–4,7 min | ✅ „about“ / „about twice“ |
| S09 | 3 000 W / 230 V ≈ 13 A; britská zástrčka 13 A | 13,04 A; BS 1363 má pojistku max. 13 A | ✅ |
| S10 | 3 000 W / 120 V = 25 A | 25,0 A | ✅ |
| S11 | 15 A okruh ≈ 1 800 W | 15 × 120 = 1 800 W | ✅ |
| S16–S17 | ztráty ∝ I²; 120 → 230 V dá ~čtvrtinu | (120/230)² = 0,272 | ✅ „about a quarter“ |
| S19 | 16 A × 230 V ≈ 3 700 W | 3 680 W | ✅ |
| S34 | 3 000 W / 400 V = 7,5 A | 7,5 A | ✅ |
| S46 | 100 MW při 400 V (sdružené) ≈ 144 000 A na vodič | 10⁸ / (√3 × 400) = 144 338 A | ✅ |
| S47–S48 | při 400 kV 144 A, 1 000× méně proudu, 10⁶× méně tepla ve vodiči stejného odporu | 10⁸ / (√3 × 400 000) = 144,3 A; poměr 1 000, druhá mocnina 10⁶ | ✅ obojí je sdružené napětí, srovnává se totéž |

## Tvrzení

| scéna | tvrzení | zdroj | závěr |
|---|---|---|---|
| S04 | UK 230 V, USA 120 V jmenovitě | SI 1994/3021; ANSI C84.1 | ✅ |
| S12 | většina amerických konvic ~1 500 W | běžná nabídka trhu; vazba na limit 15A okruhu (12,5 A); UL limit 1 500 W **nedoložen** | ✅ formulace „most… around“, bez tvrzení o předpisu |
| S21–S24 | americké domy 120/240 V split-phase, 240 V pro sušičky, trouby, ohřívače, klimatizace, nabíječky | standardní rezidenční přípojka; byty často 120/208 ze třífáze | ✅ „almost every house“ |
| S29 | zlomek ampéru přes hrudník může rozvrátit rytmus srdce | IEC 60479-1: práh fibrilace komor řádově desítky mA při delším působení | ✅ |
| S31 | 120 V může zabít | IEC 60479-1; běžné úrazy | ✅ |
| S35–S37 | mnoho evropských domácností má třífázovou přípojku 230/400 V, ne každá | IEC 60038 (230/400 V); Electrical Installation Guide | ✅ (formulace uživatele z v0.1) |
| S38 | 400V zásuvky v průmyslu existují | IEC 60309 (červené třífázové zásuvky) | ✅ |
| S39 | oblouk při rozpojení | ne každé rozpojení dělá viditelný oblouk | **opraveno** na „under load… an arc can briefly jump the gap“ (návrh uživatele) |
| S44 | Evropa 400 kV, Severní Amerika přes 700 kV | ENTSO-E: 380/400 kV páteř (Ukrajina má i 750 kV); AEP 765 kV, Hydro-Québec 735 kV | **opraveno** na „much of Europe's grid“ (návrh uživatele) |
| S49 | USA ~5 % ztrát v přenosu a distribuci | EIA FAQ, průměr 2018–2022 ~5 % | ✅ |
| S53–S55 | v USA malý transformátor pro pár domů, v Evropě jedna stanice pro desítky až stovky domů; rozdíl je i architektura | Wikipedia *Distribution transformer* (předměstí USA 1–3 domy); Electrical Installation Guide (LV síť v Sev. Americe prakticky neexistuje, evropská stanice zásobuje okruh ~300 m); UK stanice 315–1 000 kVA = celá čtvrť | ✅ |
| S59 | Pearl Street 1882, „one of the first“ | ETHW Milestone (4. 9. 1882); Holborn Viaduct v Londýně dřív ve stejném roce | ✅ „one of the first“ |
| S60–S61 | měď drahá; žárovky navržené na ~100 V, stanice 110 V DC kvůli úbytku | ETHW Milestone (dvouvodičový systém 110 V DC); Smithsonian (uživatel) | ✅ |
| S62 | třívodičový systém 110/220 V „then“ | Sulzberger (ETHW): brzy nahradil dvouvodičový kvůli mědi; první stanice Sunbury, PA, 4. 7. 1883 | ✅ chronologie sedí (až po Pearl Street) |
| S63 | „same idea“ jako 240 V v USA | dva poloviční obvody kolem středního vodiče | ✅ „same idea“, ne „přímý potomek“ |
| S64 | 110 → 115 → 117 → 120 | EEI-NEMA 1949 → ANSI C84.1-1954: **117/234 V**; ANSI C84.1-1970: **120/240 V** (ECM, PG&E). Hodnota 115 V jen z neformálních zdrojů | **opraveno** na „110, then 117, and finally 120“ |
| S65–S66 | BEW 1899 přešla na 220 V, náklady na přestavbu zákazníků pokryla úspora vodičů | Hughes, *Networks of Power* (1983), s. 193 (přes Wikipedia *Mains electricity*); Phase to Phase, kap. 1 (úspora ve ztrátách) | ✅ sekundární, ale odborné |
| S67 | „New kinds of lamps could handle it.“ | oba zdroje: lampy s **kovovým** vláknem — jenže ty jsou z let 1902–1910 (osmium, tantal, wolfram), v roce 1899 se svítilo uhlíkem. Anachronismus ve zdrojích | **škrtnuto**; zůstalo „networks were still small“ (Berlín 1910: přípojku jen 3,5 % domácností) |
| S68 | „America by then had millions of… homes built for 110“ | v USA kolem roku 1900 mělo elektřinu jen pár procent domácností, „millions of homes“ neplatí | **přepsáno**: USA začaly dřív, síť rostla na 110 V a každý nový dům zdražoval přechod |
| S69–S70 | Británie 240, kontinent 220, setkání na 230; Británie 1995 jen na papíře | SI 1994/3021: od 1. 1. 1995 230 V +10/−6 % (216–253 V), přechodná fáze harmonizace CENELEC; dodavatelé napětí nesnížili (TLC Direct) | **upřesněno**: kontinent přešel jindy, rok 1995 je britský |
| S72 | Japonsko 100 / 200 V | KEPCO (uživatel); jednofázová třívodičová přípojka 100/200 V | ✅ |
| S74 | „a light bulb from 1882“ | Edisonova žárovka je z let 1879–1880, ale v roce 1882 šlo o žárovku systému Pearl Street | ✅ obrazně, ponecháno |

## Zdroje

- EIA, *How much electricity is lost in transmission and distribution?* (FAQ)
- ECM, *A History Lesson in Standardizing Voltage and Frequency*; PG&E, *Voltage Tolerance*
- ETHW, *Milestones: Pearl Street Station, 1882*; Sulzberger, *Edison and Pearl Street*
- Pennsylvania historical marker, Sunbury, 1883
- legislation.gov.uk, SI 1994/3021; UK Power Networks, *Voltage changes*
- Wikipedia, *Mains electricity* (cituje Hughes 1983, s. 193); Phase to Phase, *Networks for Electricity Distribution*, kap. 1
- Schneider Electric, *Electrical Installation Guide — LV distribution networks*; Wikipedia, *Distribution transformer*
- IEC 60479-1, IEC 60038, IEC 60309
