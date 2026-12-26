# 196 — fact check (script 0.3)

2026-12-07. Zdroje s URL a doslovnými citacemi jsou v `research.md`
(dvě rešerše + „doplněk" k fact checku). **P** = primární, **S** =
sekundární. Scény podle číslování 0.3.

## Co fact check změnil (0.2 → 0.3)

| scéna | bylo | je | proč |
|---|---|---|---|
| S07 | *Some of them have a name for themselves. Orthodox.* | *Their fans even have a name for them. Orthodox file managers.* | termín pojmenovává **programy**, ne uživatele (Bezroukov: „orthodox file managers"); že si tak říkají uživatelé, doloženo není |
| S08 | *The man who coined that term* | *The man who says he coined that term* | jediný doklad je jeho vlastní tvrzení (*„I introduced the term … in 1996"*), nejstarší dohledaný text je z 1998 |
| S09 | *for four decades* | *for decades* | spor je doložený od 1998 (Bezroukov), Fidonet „před 20–25 lety", 2012, 2025 — ne od 1986 |
| S20 | *labelled along the bottom of the screen* | *labelled right there on the screen* | recenze 1986 zná konfigurovatelné „function key window", ale **kde** na obrazovce, neříká |
| S32 (dř. S33) | *A new build appeared in December 2026.* | *It is still being developed today.* (sloučeno do S32) | build 2026-12-06 je **CI build** (tag `ci/…`, jeden skoro na každý commit), ne vydání; poslední stabilní 3.0.6666 z 24. 3. 2026 jen podle Wikidat. Dokládá jen to, že vývoj běží |
| S37–S38 | *He called it Servant Salamander. Why should … the story goes* | rok 1997 + *he and a friend wondered … So it became Servant Salamander.* | příběh jména má **primární** zdroj (README Open Salamander): brainstorming Šolína s kamarádem Pavlem Schreibem; 1.0 vyšla 15. 8. 1997 (changelog Altap) |
| S64 | citace *„…love for Midnight or Norton Commander"* | *„I never understood the fervent love..." … about Midnight and Norton Commander.* | v originále *„midnight/norton commander"* — v uvozovkách nesmí být parafráze |
| S67 | *There's no large study* | *We couldn't find a single large study* | absenci nelze tvrdit, jen že jsme ji nenašli |
| S70 | *did best overall … hardly any significant differences* | *was faster on most tasks: sorting, deleting, searching through subfolders.* | věta studie *„hardly any significant differences"* stojí v metodickém oddílu a **klame**: výchozí správce byl signifikantně rychlejší u úloh 1/7/8 (řazení), 3 (mazání obrázků), 5 (hledání v podsložkách) — 5 z 8 |
| S73–S75 | *Because of who was tested. The participants weren't experienced two-panel users.* | *Look at who was tested. Everyone worked on the system they were most comfortable with… The study never says whether any of them had used two panels before. So one tool came with years of practice. The other, quite possibly, with none.* | **studie zkušenost s dvoupanelovými správci nezjišťovala** (ptala se jen na CLI); doložené je jen, že každý pracoval na OS, který mu je nejbližší. „Nezkušení" byl náš předpoklad |
| S76 | *And that's exactly what the argument is really about.* | *And that, arguably, is what…* | od S76 je to **výklad**, ne zjištění studie (studie vysvětlení přes zvyk u dvou panelů nenabízí) |
| S81 | *both sides are describing* | *both sides may be describing* | totéž |

**Výklad S76–S82 („první setkání × tisící použití") je hypotéza.** Nic
z toho studie netvrdí ani nevyvrací; scénář to označuje *arguably*
a *may*. Studie sama výhodu dvou panelů v úloze 2 vysvětluje rozložením
(*„the advantage of having two separate views next to each other"*).

## Tvrzení po scénách

| scéna | tvrzení | závěr | zdroj |
|---|---|---|---|
| S01–S02 | F5 kopíruje, F8 maže; popsáno v časopise 1986 | ✅ *„pressing F8 can delete all of them, or pressing F5 will copy them all"* | COMPUTE! č. 79, 12/1986 (P) |
| S03 | programy aktualizované v 2026 se stejnými klávesami | ✅ TC 11.58.1 29. 10. 2026 (řádné vydání), Double Commander 1.2.11 8. 11. 2026, mc commit 30. 11. 2026; F5 Copy / F8 Delete v man mc a v TC | ghisler.com/whatsnew (P), GitHub (P), man mc (P) |
| S03 | „Forty years" | ✅ 5/1986 → 12/2026 = 40 let 7 měsíců (i od 12/1986 = 40 let) | výpočet |
| S04 | dva seznamy vedle sebe | ✅ recenze 1986: *„the two display windows which list your files"* | COMPUTE! (P) |
| S07–S08 | „orthodox file managers", *„OFM paradigm or even OFM religion"*, *„sects"* | ✅ doslovně | softpanorama OFM Bulletin 1998 (P, autor) |
| S13 | PC v polovině 80. let: příkazový řádek, text 80×25 | ✅ standardní textový režim MDA/CGA/EGA | obecně známé |
| S14 | DIR, CD, COPY | ✅ příkazy MS-DOS | obecně známé |
| S16 | Socha začal 1984 | ✅ slabě: *„I started work … in the fall of 1984"* (osobní sdělení Bezroukovovi) | softpanorama (S, cituje Sochu) |
| S17 | Peter Norton Computing, 1986, Norton Commander | ✅ | COMPUTE! (P) |
| S18 | ne nutně první, ale zpopularizoval | ✅ starší dvoupanelový program nedoložen, prvenství taky ne — formulace odpovídá | research §1 |
| S20 | klávesy popsané na obrazovce | ✅ „function key window" | COMPUTE! (P) |
| S21 | PC „often had no mouse at all“ (doplněno 2026-12-13) | ✅ myš u PC byla placený doplněk: Microsoft Mouse 1983 za 195 USD, ze 100 000 vyrobených prodáno ~5 000; NC je ovládaný klávesnicí | Wikipedie Microsoft Mouse (S), Microsoft Buxton Collection (P) |
| S21–S22 | 80 sloupců napůl, v panelu jméno, velikost, datum | ✅ v režimu Full (40 znaků na panel); recenze 1986: *„names with size and date"* | COMPUTE! (P), nápověda NC 5.0 (P) |
| S23 | Santa Monica | ✅ sídlo PNC | COMPUTE! (P) |
| S25 | klony ve východní Evropě | ✅ Volkov (UA), DOS Navigator (MD), M602 (ČS), FAR (RU) | research §4–6, A |
| S26 | Volkov, Ukrajina, assembler | ✅ slabě (Wikipedie, archiv vvv.kiev.ua 2001, fanouškovský web „from Kiev") | S |
| S27 | pod 64 KB | ✅ **změřeno**: VC.COM 4.00 = 65 126 B = 63,6 KiB | archiv distribuce (P) |
| S27 | „menší než jedna fotka v telefonu" | ✅ fotka 12 Mpx JPEG ~2–4 MB, tj. 30–60× víc | odhad, řádově bezpečné |
| S28 | Moldavsko, malý tým, DOS Navigator 1991 | ✅ tři autoři, Kišiněv, první řádek 20. 4. 1991 | Wikipedie, softpanorama (S) |
| S29 | „NC synonymem DOSu" — podle pamětníků | ✅ jako vzpomínka: *„blue screen of Norton Commander became the synonym of DOS"*; Habr: *„Многие пользователи даже не подозревали…"* | softpanorama, Habr (S) — formulováno „people who lived through it say" |
| S30–S31 | FAR 1996, Jevgenij Rošal, autor RARu | ✅ far100b.rar 10. 9. 1996; RAR 1993 | farmanager.com (P, archiv), Wikipedie (S) |
| S31 | RAR „usually packed files tighter than ZIP“ (doplněno 2026-12-13) | ✅ LoC: *„RAR archives usually provide a noticeably higher compression ratio than ZIP“* | loc.gov fdd000450 (P), Wikipedie RAR (S) |
| S31 | „could split a big archive into pieces that fit on floppy disks“ | ✅ vícesvazkové archivy (.rar, .r00, .r01…) od raných verzí, velikost svazku volitelná; tvrzení je o velikosti kusu, ne o motivaci | Wikipedie RAR (S) |
| S32 | stovky pluginů: archivy, FTP, síť | ✅ 915 pluginů od 352 autorů (1/2026); archivy, FTP, síťový prohlížeč jsou pluginy | PlugRing, farmanager.com (P, archiv) |
| S32 | vyvíjí se dodnes | ✅ commity/CI buildy prosinec 2026 | GitHub FarGroup (P) |
| S33–S36 | Habr 2011, ~5 000 hlasů, TC 44 %, FAR 20 %, ~1/5 nepoužívá | ✅ 4 958 hlasů; 43,71 / 19,77 / 20,96 % | habr.com/ru/articles/129331 (P) |
| S36 | čtenáři Habru převážně z IT | ✅ charakter webu; výhrada samovýběru je ve scénáři | — |
| S37 | Praha, student ČVUT, 1997 | ✅ *„developed by Petr Šolín while he was studying at the Czech Technical University. He released it as freeware in 1997."* | README Open Salamander (P), changelog Altap (P) |
| S38 | jméno: proč commander, když má sloužit | ✅ *„a good file manager serves its users rather than commands them"* | README (P) |
| S39–S40 | Angličan v Česku 2014, TC na všech strojích, „type with my feet" | ✅ doslovná citace (zkrácena o „or something") | HN lproven 2025-09-17 (P, anekdota; identita neověřena) |
| S41–S42 | TC 1993, Ghisler, Švýcarsko; přejmenování po dopisu právníků | ✅ 25. 9. 1993; dopis advokátů vlastníka známky v létě 2002 | ghisler.com/name.htm, imprint (P) |
| S44 | Windows 95 přinesly Průzkumník; základní pohled jedna složka | ✅ | Microsoft blog (P), Wikipedie (S) |
| S47–S48 | 1994, de Icaza, „clone of the DOS Norton Commander", MouseLess Commander, udržovaný | ✅ | tirania.org 2009 (P), mc-devel (P), GitHub (P) |
| S50 | de Icaza spoluzaložil GNOME | ✅ *„founded in 1997 by two students, Miguel de Icaza and Federico Mena"* | gnome.org/about (P), oznámení gtk-list 15. 8. 1997 (P) |
| S51 | Nautilus: F3 přidá druhý panel | ✅ „E_xtra Pane" na F3 ve zdrojáku 3.4.2 | GNOME git (P) |
| S52 | 2012 odstraněno | ✅ NEWS 3.5.2 (6/2012) *„Remove extra panes"*, 3.6.0 24. 9. 2012 | GNOME (P) |
| S53 | *„The combination of panes and tabs is just too much."*; snap vedle sebe | ✅ McCann: *„…useful before GNOME 3 had side by side window mode"* | bugzilla 676858 (P) |
| S55 | *„I use the Extra Pane feature ALL THE TIME … This was a major mistake"* | ✅ (zkráceno: v originále „…mistake to remove this much beloved feature") | bugzilla 696880 (P) |
| S56 | Mint forkoval Nemo, „partly to keep features GNOME was taking out" | ✅ Clem 4. 9. 2012: *„It removes features we consider requirements"* — dva panely výslovně nejmenuje, proto „partly" a obecně „features" | blog Linux Mint (P) |
| S57–S58 | o pět let později, *„Split panel doesn't fit on our design for Nautilus."*, zavřeno | ✅ 8. 5. 2017, WONTFIX | bugzilla 782339 (P) |
| S59–S60 | 2026 PowerToys, 5 hlasů, spolupracovník (ne oficiální MS): taby nebo Snap | ✅ #45615, 14. 2. 2026, role COLLABORATOR | GitHub (P) |
| S61 | čtrnáct let od sebe | ✅ 2012 → 2026 | výpočet |
| S62 | *„don't replace a real, single-window dual-pane layout"* | ✅ doslovně (žadatel) | GitHub #45615 (P) |
| S62b | dvě okna o sobě nevědí; v dvoupanelovém správci F5 kopíruje do druhého panelu (doplněno 2026-12-13) | ✅ NC/TC/mc/FAR: F5 nabídne jako cíl adresář protějšího panelu; Průzkumník nemá příkaz „kopíruj do vedlejšího okna“ (přetažení nebo schránka) | nápověda TC a mc (P) |
| S63 | vlákno HN o mc, přes 300 komentářů | ✅ 310 komentářů, 525 bodů, 17. 9. 2025 | HN 45271481 (P) |
| S64–S65 | citace z obou stran | ✅ doslovně | HN 45273284, 45278931 (P) |
| S67 | velkou studii jsme nenašli | ✅ hledáno ACM/CHI, nenalezeno | research D |
| S68–S69 | Řezno, studentský projekt, 30 lidí, 8 úloh; výchozí správce × dvoupanelový × CLI | ✅ v rámci subjektů, vyvážené pořadí | wiki.mi.ur.de group_f (P, nerecenzováno) |
| S70 | výchozí rychlejší u většiny úloh: řazení, mazání, hledání v podsložkách | ✅ signifikantně u 5 z 8 | evaluation of the study (P) |
| S71 | porovnání složek: dvoupanelový nejrychlejší, nesignifikantně | ✅ p = 0,066 | tamtéž (P) |
| S74 | OS, se kterým jsou nejvíc sžití; zkušenost s dvěma panely studie neuvádí | ✅ *„let each participant use the OS he feals most comfortable with"* | study design (P) |
| S75–S82 | „známý × možná neznámý nástroj", první × tisící použití | ⚠️ **výklad**, ne zjištění; ve scénáři označeno *quite possibly*, *arguably*, *may* | — |
| S84 | F5 kopíruje, F8 maže i po čtyřiceti letech | ✅ viz S01–S03 | — |

## Oprava po nahrání (2026-12-13): graf S34–S36

Graf ankety Habr měl čtyři pruhy a třetí „OTHER TWO-PANEL 16 %“ byl **dopočtený
zbytek do 100 %** — spadlo do něj i 11,54 % „Я не пользуюсь Windows“ (572 hlasů).
Skutečně ostatní dvoupanelové správce mají 200 hlasů, **4,03 %**. Chybu našel
fact check shortu 196/03 při čtení ankety (8 možností, jedna volba, součet 4 958).
Hlas byl správně (TC 44, FAR 20, asi pětina bez dvoupaneláku), chyba byla jen
v kresbě. Opraveno v `_kit.py` (počty hlasů s `assert`), pět pruhů: TC 44, FAR 20,
OTHER TWO-PANEL 4, NO TWO-PANEL 21, DON'T USE WINDOWS 12 %. Video `dXADPsnBfyE`
se kvůli tomu maže a nahrává znovu.

## Otevřené / vědomě ponechané

- **S16 Socha 1984** stojí jen na Softpanoramě (cituje Sochovo osobní sdělení). Ponecháno, ve hře je jen rok začátku práce.
- **S26 Volkov na Ukrajině** jen sekundárně. Ponecháno, nic dalšího na tom nestojí.
- **S39–S40** — jedna anekdota z HN, identita autora neověřena. Ve scénáři výslovně „in his words".
- **Mac ve studii** měl jako výchozí správce Finder z macOS 10.4 (jediný dostupný na univerzitě) — detail, scénář o něm nemluví.

## Nezávislý průchod celého videa (2026-12-25)

Čerstvý agent, `factcheck.md` neviděl. **Blokuje nahrání, dokud není S39 opravená.** Znění v hlase čeká na uživatele.

| scéna | co bylo špatně | zdroj | návrh |
|---|---|---|---|
| **S39 (hlas), short 03/S01** | *Englishman*, *first office job*: autor (lproven) přišel z Anglie, ale píše *„I'm an Irish citizen“*; šlo o *„my first job in a Windows company“*, jinde *„in my 2nd job“* | HN 45273306, 43654100, 37349275 (P, přečteno) | *And one man who moved from England / to the Czech Republic in 2014 / described a company he worked for there.* |
| S70, S72 (obraz) | „5 : 0 tasks with a significant win“: úlohy 1, 7, 8 byly jeden společný test, průkazné jsou tři druhy úloh | wiki.mi.ur.de, evaluation (P, Wayback) | 3 : 0, KINDS OF TASK; třídění se svorkou |
| S03 (obraz) | Midnight Commander pod „UPDATED IN 2026“, poslední vydání 4.8.33 (2025), v roce 2026 jen commity | GitHub tags (P) | jiný popisek |
| S61 (hlas) | *You don't need a second panel*: spolupracovník se ptal *„Is this sufficient for your needs?“*; 14. 12. 2026 zavřeno jako duplikát otevřeného #23980, ne zamítnuto | GitHub #45615, #23980 (P, přečteno) | *almost the same suggestion. / Do you really need a second panel?* |
| S08 (titulky) | *„or even a religion“* v uvozovkách, originál *„or even OFM religion“* | softpanorama 1998 (P) | uvozovky pryč, hlas beze změny |
| S53 (hlas) | *The reason given*: důvodů bylo víc | bugzilla 676858 | *One of the reasons was short.* |
| S36 (hlas) | anketa měří hlasující, ne čtenáře | Habr 129331 (P) | *But among those who voted,* |
| S27 (hlas) | *The whole program*: pod 64 KB je `VC.COM`, balík je větší | archiv distribuce (P) | *The main program* |
