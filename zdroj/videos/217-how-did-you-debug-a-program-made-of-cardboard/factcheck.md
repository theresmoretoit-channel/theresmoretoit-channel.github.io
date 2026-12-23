# 217 — fact check (scénář 0.2, 2026-12-22)

✅ doloženo · ⚠️ doloženo s výhradou

Prameny:
- **F** Dale Fisk, *Programming with Punched Cards*, 2005, ibm1401.computerhistory.org (čteno celé) — osobní paměti, jeden svědek
- **M56** IBM, *FORTRAN Programmer's Reference Manual* pro 704, 15. 10. 1956 (CHM, sken s OCR, příslušné strany)
- **C63** *CTSS: A Programmer's Guide*, MIT 1963, úvod · **C50** CTSS 50th anniversary, IEEE CS 2011
- **AS** Astronomy, *Elaine Denniston: The woman who corrected Apollo's code* · **BH** MIT Black History Project, přepis videa 2019
- **IBM** ibm.com/history/punched-card · **J** Douglas W. Jones, Univ. of Iowa · **WK** Wikipedia: Keypunch
- **HV** Harvard SEAS 2021, *Mark 1, rebooted* · **L** J. Landau, konference ADS-L, 23. 12. 2024 (pamětník)
- **R** Ken Shirriff, righto.com 2019, historie 80×24 · **CHM** Computer History Museum · **N** NASA, Mariner 1

| scéna | tvrzení | ověření |
|---|---|---|
| S01 | ~1973, inženýr IBM, první program | ✅ F: „must have been about 1973“ |
| S02–S05 | chybějící čárka, řádek na papír, Maria, starý štítek do koše | ✅ F |
| S07 | pak další chyba | ✅ F: „Again there was an error message, but a different one“ |
| S08 | dvě až tři opravy denně | ✅ F: „Instead of two or three corrections a day…“ |
| S10 | 80 sloupců, 12 řad | ✅ IBM |
| S11 | znak = jeden nebo víc otvorů ve sloupci | ✅ IBM, F |
| S12 | karta = řádek; krabice ~2 000, těžká | ✅ F. ⚠️ dlouhý příkaz směl pokračovat na další kartě, říká to S15 |
| S13 | 62 500 štítků, ~5 MB, řídicí program SAGE | ✅ CHM; výpočet 62 500 × 80 = 5,0 MB |
| S15–S16 | sloupce 1–5, 6, 7–72, 73–80 nečteny | ✅ M56 |
| S19 | děrování jako úřednická práce, většinou ženy | ✅ CHM (popisek „Data entry“), WK |
| S20–S21 | verifikátor, zářez na hraně | ✅ WK (IBM 056) |
| S24 | Denniston, od 1966, bez zkušenosti s programováním | ✅ BH, AS |
| S25–S26 | levá a pravá závorka, chodila to říct | ✅ AS, BH |
| S27 | běh většinou přes noc, jedna chyba ho mohla zkazit | ✅ AS |
| S30–S32 | čárka → tečka, mezery ignorovány, nová proměnná 1,1 | ✅ M56 (mezery); `DO10I = 1.100` je platné přiřazení |
| S33–S34 | Mariner 1 tím nezanikl, chyběla čárka nad písmenem | ✅ N. ⚠️ byla to jedna ze dvou příčin (druhá výpadek antény), proto „has a different slip“, ne „blames“ |
| S37–S38 | okénko in/out, operátor | ✅ F, usask 1966 (M. Taylor popisuje totéž). ⚠️ „in most places“ je zobecnění |
| S39 | čekal, šel domů, ráno výsledek | ✅ F |
| S40–S41 | „several hours … if not a complete day“, většina velkých počítačů | ✅ C63 doslova; C50 mluví o „24-hour turnaround“ |
| S42 | zbytek byla fronta | ⚠️ náš výklad C63 („slow man-computer interaction“) |
| S44 | záplaty na Mark I | ✅ HV. ⚠️ HV píše „program tape or card“, říkáme jen pásku. Záplaty jsou vidět i na fotce pásky (Commons), kterou scéna používá |
| S45 | nový štítek je snazší než záplata | ✅ L: kopie štítku ~10 s, záplata by zakryla sousední otvory a mohla zaseknout čtečku |
| S45 | 19 let, nikdy neviděl záplatu | ✅ L: 1965–1984 |
| S50 | šikmá čára fixem | ✅ F, Wikipedia (punched card era) |
| S51 | čísla ve sloupcích 73–80 | ✅ M56, F, J |
| S52 | třídička po jedné číslici, 1 000/min | ✅ IBM 83 manuál (1 000/min, přes výsledky hledání). ⚠️ stroj ve Fiskově laboratoři mohl být jiný, proto „a fast one“ |
| S53–S58 | historka s kopancem | ✅ F (z druhé ruky: vyprávěl mu ji kolega). Jméno vynecháno záměrně |
| S59–S64 | druhý počítač, sekretářky, program se vydával za čtečku | ✅ F |
| S65 | konec Mariiny práce | ✅ F |
| S69 | 80 znaků, aby řádek pojal štítek; ostatní převzali | ✅ R: „The 80-character width allowed the terminals to take the place of 80-column punch cards for data entry“ (IBM 2260, 1965; 3270, 1971). ⚠️ existovaly i modely se 40 znaky, proto „built screens“, ne „all screens“ |
| S70 | terminál dodnes 80 | ✅ výchozí 80×24 u xterm, GNOME Terminal, macOS Terminal . GNOME Terminal ověřen ve schématu na disku (`org.gnome.Terminal.gschema.xml`, `default-size-columns` = 80); xterm a macOS z obecné znalosti |
| S71 | 1928 | ✅ IBM, J |
| S72 | balíček do koše, „like a pallbearer“ | ✅ F: „feeling like a pallbearer at my own funeral“ |

## Ze zdroje zamítnuto

- „people were already writing … before the keyboard“: děrovačka je klávesnice.
- Zalepování děr ve štítcích jako běžná oprava: doklad chybí, pamětník to popírá.
- „patch could be something you physically attached to your source code“: jen u Mark I.

## Nezávislý průchod celého videa (2026-12-22, agent bez přístupu k tomuhle souboru)

F = Fisk (columbia.edu, fisk.pdf). U S42, S45, S59 a S64 jsem zdroj po agentovi otevřel sám, u ostatních stojí jeho citát z manuálu.

| scéna | co bylo špatně | zdroj | oprava (scénář 0.3) |
|---|---|---|---|
| **S64** | **CHYBA:** „no window, no tray“. Pro výtisk se dál chodilo k OUT; zmizely formuláře, štítky a IN. Výš v tabulce mělo „✅ F“ neprávem | F, s. 15–16: „piles of computer printout grew on the ‘out’ counter“ | „No form, no cards, no tray marked in.“, v obraze výtisk v OUT, bledne jen IN |
| S59 | „it was the secretaries“ jako příčina; spouštěč byl systém MFT | F, s. 14 | „it started with the secretaries“ |
| S62 | chybělo stěhování programu na počítač programátorů | F, s. 14 | doplněno |
| S42 | „The rest was the queue“; do čekání patří i děrování a studium výpisu | CTSS 1963, s. 1 | „Most of the rest was waiting“ |
| S45 | dojem, že štítky nikdo nezáplatoval; dva pamětníci ano | retrocomputing.SE 16402, softwareengineering.SE 262740 | „A few people did plug a wrong hole.“ |
| S15 | sloupce 1–5 nejsou pořadí řádku, nýbrž nepovinné návěští | IBM C28-6515 | „optional label“, v obraze LABEL |
| S20 | „When it really mattered“; ověřování bylo běžné | IBM 56, A24-1018 | „Very often“ |
| S37, S69 | „In most places“; „so that“ jako úmysl IBM | bez zdroje na zobecnění | „In many places“; „so“ |

Nezměněno: S44 (programy Mark I na pásce platí, štítky nesly hlavně data), S24, S16, S52, S32 (drobnosti).

**Po poslechu draftu (0.5):** S11b–S11d ✅ kód IBM 029: 12 + 1–9 = A–I, 11 + 1–9 = J–R, 0 + 2–9 = S–Z, čárka 0-3-8 (`assert` v `stitek.py`).
S44 „The full story is in our video about cookies and zombies“ = 212, scény S38–S43.

**Námitky do komentářů:** záplaty štítků existovaly, ale ucpávka vypadávala; „patch“ v ACM 1954 znamená vložený kus kódu; 80 sloupců: Datapro 1974 přiřazuje 80 znaků štítkům a 72 dálnopisu; štítek z roku 1928 měl 80 sloupců, ale 12 řad až od 1930; Mariner 1 nebyla pomlčka (NASA).

**S34b, S34c (Fred Webb, přidáno 2026-12-22):** ✅ přečteno v originále, RISKS 9.54 (12. 12. 1989): v NASA v létě 1963; příkaz „in exactly the form“;
výsledky „close, but not accurate enough“; hledal ho **kolega** z kanceláře „a couple of weeks“; program „had been used during the Mercury flights“;
„never blamed for any actual failure of a space flight“. Jediný svědek, vzpomínka po 26 letech.
