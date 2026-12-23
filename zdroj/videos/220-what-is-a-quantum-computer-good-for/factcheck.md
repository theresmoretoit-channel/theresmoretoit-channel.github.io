# Fact check — 220, scénář 0.2 (2026-12-22)

Preprinty jsou označené. „Spočítáno“ = přepočet v Pythonu, ne z paměti.

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S02 | umí totéž co notebook, ale pomaleji | teoreticky ano (kvantový počítač umí každý klasický výpočet). „Old phone would beat it“ je náš závěr z rychlosti kroku: Babbush 2021 bere nejméně 17 ms na kvantový krok proti 33 ns | OK, úsudek |
| S03–S04 | „zkouší všechno naráz“ zavádí | Aaronson, předmluva ke knize Ch. Ferrieho, [arXiv 2405.15838](https://arxiv.org/abs/2405.15838): *„Sorry, no, that's too good to be true… the contributions to the amplitude of each wrong answer cancel“* | OK |
| S07 | nejhůř tři pohledy | po třech prázdných je jasná čtvrtá | OK |
| S09, S15 | přečtu jednu náhodnou, po kroku 1 pořád 1/4 | amplitudy ½, ½, −½, ½ → druhá mocnina ¼ u všech | OK, spočítáno |
| S16–S18b | tři na nule, čtvrtá se zdvojnásobí, jeden dotaz | průměr ¼; zrcadlení: ½ → 0, −½ → 1 | OK, spočítáno, u čtyř možností přesně |
| S13 | číslo může být záporné | amplitudy jsou obecně komplexní; tady stačí znaménko | OK, zjednodušení |
| S19 | Grover 1996 | STOC 1996 | OK |
| S23 | milion krabic: průměrně půl milionu × pod 800 | N/2 = 500 000; π/4·√N = 785 | OK, spočítáno |
| S25–S26 | 320 dní proti jednomu jádru, 880 let proti tisíci | Babbush a kol. (Google), PRX Quantum 2021, [arXiv 2011.04149](https://arxiv.org/abs/2011.04149), tab. I: simulované žíhání na SK modelu, S = 1 → 320 dní, S = 10³ → 880 let. Je to **jeden příklad** a dobový povrchový kód; ideální dolní mez tamtéž je 2,4 h / 100 dní | OK, „one problem“ v hlase nechat |
| S29 | Shor 1994, skrytý rytmus | hledání periody | OK |
| S33 | Feynman 1981, citát | Preskill, [arXiv 2106.10522](https://arxiv.org/abs/2106.10522), doslova; přednáška květen 1981, tisk 1982 | OK |
| S35 | 70 částic → přes 10²¹ čísel | 2⁷⁰ = 1,18 × 10²¹; i po 1 bajtu přes zettabajt | OK, spočítáno. Nejhorší případ; skutečné molekuly bývají snazší, o tom je S46 |
| S38–S40 | bakterie, amoniak, klastr hlavně železo a síra, mechanismus neznámý | Reiher (arXiv 1605.03590), Zhai (Fe₇MoS₉C), Chan na [quantumfrontiers.com](https://quantumfrontiers.com/2026/03/12/the-femo-cofactor-and-classical-and-quantum-computing/) | OK |
| S38–S39 | **netvrdit úsporu energie** | Chan tamtéž: bakterie spotřebují energie spíš víc než továrna. Scénář mluví jen o teplotě | OK, hlídat v obraze |
| S41 | návrh 2017 | Reiher a kol., PNAS 2017 (preprint 2016) | OK |
| S42 | první verze šla na notebooku za pár hodin | Chan tamtéž: *„a few hours of calculation on a laptop“* | OK |
| S44 | Google koncem 2025: SHLUK nikdo nevyřešil dost přesně na výklad jeho chemie (ne „test“) | [arXiv 2511.09124](https://arxiv.org/abs/2511.09124) v3, 4. 12. 2025: *„despite intense effort, no classical method has solved its electronic structure to the accuracy needed for definitive chemical insight“* | OK. V1 je z listopadu, proto „Late in 2025“ |
| S45–S46 | Chan leden 2026, hodně počítačů, řazení jednoduchých stavů | Zhai a kol., [arXiv 2601.04621](https://arxiv.org/abs/2601.04621), preprint; jen DMRG část 2,77 mil. hodin jader; *„ranking many competing, but largely simple, states“* | OK, „said they'd done it“ |
| S47 | jen klidový stav, trvalo to roky | [Quanta, 29. 5. 2026](https://www.quantamagazine.org/key-chemistry-question-answered-no-quantum-computer-required-20260529/), i protinázor J. Whitfielda | OK |
| S49 | IBM + Chicago, červenec 2026, klasicky prakticky nedosažitelné | [UChicago News](https://news.uchicago.edu/story/ibm-uchicago-demonstrate-quantum-advantage-outperforming-traditional-computers-quantum), *„beyond the practical reach of classical computers“* | OK, tvrzení firmy |
| S50 | o dva týdny později, 256 čipů | Manabe, Gu, Pan, [arXiv 2608.13110](https://arxiv.org/abs/2608.13110), preprint: v1 13. 8. 2026 (oznámení IBM 30. 7.), 32 × 8 H100, 37,3 min | OK, spočítáno |
| S50 | těžší verze, listopad, osm čipů | tamtéž (*„motivated a revised 64-qubit experiment“*) + Qiu a kol., [arXiv 2611.32757](https://arxiv.org/abs/2611.32757), preprint 24. 11. 2026: osm GPU, vyšší věrnost než hardware | OK |
| S51–S52 | jiné pokusy drží líp, spor trvá, úlohy vybrané pro obtížnost | Hangleiter [2603.09901](https://arxiv.org/abs/2603.09901) (výhoda nastala) × Hagar [2607.07530](https://arxiv.org/abs/2607.07530) (skoro vše padlo) | OK |
| S53 | chyba zhruba v jednom kroku z tisíce | Quantinuum Helios, průměr dvouqubitových operací 7,9(2) × 10⁻⁴ ([arXiv 2511.05465](https://arxiv.org/abs/2511.05465), abstrakt a tabulka, přečteno); Willow CZ 2,8 × 10⁻³ (arXiv 2408.13687) | OK jako „a good machine“ |
| S54 | po tisíci krocích asi 1 ku 3, potřeba miliardy | 0,999¹⁰⁰⁰ = 0,368, platí při nezávislých chybách, proto „at that rate“; Hangleiter: *„billions of logical gates“* (u šifer) | OK, spočítáno |
| S55 | oprava chyb předvedena | Willow, 101 qubitů na jeden logický (arXiv 2408.13687) | OK |
| S56 | oprava chyb stojí qubity a čas, z velké části proto jsou kroky pomalé | Babbush 2021, obr. 1: hlavní překážka je *„enormous slowdown when performing basic logic operations within quantum error-correction“*; jedno Toffoliho hradlo ≈ 170 µs | OK, „a big part“ |
| S57 | kolem sta tisíc qubitů a víc × dnes stovky | Kanasugi a kol. [2603.22778](https://arxiv.org/abs/2603.22778): ~10⁵, běžné odhady miliony; Hangleiter: *„low hundreds of qubits“* | OK. Alice & Bob (12/2026) uvádí pod 10 000 kočičích qubitů, proto „many estimates“ |

Nedostupné: tisková zpráva IBM (web blokuje automatické stažení), nahrazená zprávou univerzity.

## Nezávislý průchod celého videa (2026-12-23)

Čerstvý agent bez přístupu k téhle evidenci. Čísla, data, S12–S20 i citát Feynmana potvrdil. Tři věcné nálezy jsem ověřil přímo ve zdrojích:

| scéna | co bylo špatně | zdroj | oprava |
|---|---|---|---|
| S50–S51 | příběh končil tím, že klasický tým dohnal i těžší verzi. IBM ale 10. 11. 2026 zveřejnila další a ta je bez klasické odpovědi | [2611.32757](https://arxiv.org/abs/2611.32757): *„Within a week of our classical submission for DCS64, the experimenters posted a revised instance (QAT #264)“*; tracker [#264](https://github.com/quantum-advantage-tracker/quantum-advantage-tracker.github.io/issues/264), 13. 12. v #272 *„open as far as we know“* | nová S50b |
| S44 | výrok Googlu je o skutečném shluku a jeho chemii, ne o testu verze 2 | [2511.09124](https://arxiv.org/abs/2511.09124), citát výš | text, v obraze THE CLUSTER; S45 „solved the test“ |
| S47 | chybělo, že test je zjednodušený model | Chan: *„still a significant truncation of the true electronic structure of FeMo-co“* | text, v obraze MODEL, AT REST |

Zmírněno: S50 „a different team“ (v září byl ještě K. Renaud, #249), S52 „most“ místo „almost all“ (podíl nikdo nespočítal) a štítek ILLUSTRATION u S51 a S52, S55 „on a small scale, so far“, S46 tři první sloupce stejné (*„spin isomer candidates … degenerate to chemical accuracy“*, abstrakt 2601.04621v2).
Neměněno: S57 „many estimates … around a hundred thousand“. Agent uvádí Google 5/2026 89 a 167 tisíc (2605.30455) a Alice & Bob 6 808 kočičích qubitů (2610.37840); čísla jsem sám neotvíral.
**Před nahráním znovu zkontrolovat tracker #264**, jestli mezitím nepřišla klasická odpověď (změnila by S50b).

Námitky do komentářů:
- *Vybrali jste nejslabší příklady.* S47 a S51 říkají, že to neplatí obecně a že jiné pokusy drží.
- *70 částic nejde uložit, a pak 70 qubitů simulují?* Neuložili celý seznam, využili stavbu konkrétního obvodu. To je „clever idea“ z S48.
- *Aby se překlopil správný sloupec, musíte znát odpověď.* Ne, stačí ji umět zkontrolovat, jako heslo.
- *Amplitudy jsou komplexní.* Ano, pro tenhle algoritmus stačí znaménko.
- *Stačí 7 000 qubitů.* To platí pro kočičí qubity a hardware, který v tom měřítku ještě není.
