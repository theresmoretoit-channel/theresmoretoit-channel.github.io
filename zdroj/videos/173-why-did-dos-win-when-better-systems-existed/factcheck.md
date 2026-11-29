# Fact check — 173 Why Did DOS Win When Better Operating Systems Existed?

Ověřováno 2026-11-24 nad scénářem v0.3 (89 scén), třemi nezávislými
rešeršemi proti dobovým a primárním zdrojům. Opravy jsou ve v0.4, čísla
scén se nezměnila. Odkazy ze zpětné vazby (ChatGPT) sloužily jen jako
vodítko; tam, kde se jejich doklad nenašel, je to uvedeno níž.

Zkratky hlavních zdrojů:
- **[Op.]** *Caldera, Inc. v. Microsoft Corp.*, 72 F. Supp. 2d 1295 (D. Utah, 3. 11. 1999), Memorandum Opinion & Order — https://hallapproved.com/ut/cases/federal/district/1999/2336233
- **[CIS]** US DOJ, Competitive Impact Statement, *US v. Microsoft*, Civ. No. 94-1564 (1994) — https://www.justice.gov/atr/cases/f0000/0045.pdf
- **[DDJ]** A. Schulman, „Examining the Windows AARD Detection Code“, Dr. Dobb's Journal 9/1993 — https://jacobfilipp.com/DrDobbs/articles/DDJ/1993/9309/9309d/9309d.htm
- **[CHM]** Computer History Museum, „Fifty Years of the Personal Computer Operating System“ — https://computerhistory.org/blog/fifty-years-of-the-personal-computer-operating-system/
- **[DRI News]** Digital Research News 7/1983, Q1 1984, 10/1984, Q1 1985 — archive.computerhistory.org (102770751, …753, …754, …755)

## Výpočty

| scéna | tvrzení | výpočet | závěr |
|---|---|---|---|
| S02, S41 | 240 $ je šestinásobek 40 $ | 240 / 40 = 6 | ✅ PC Mag 6/1982 sám píše „six times the price of PC-DOS“ |
| S27 | víceuživatelský systém potřeboval „many times“ 16 KB | Xenix min. 256 KB (BYTE 1/1984, s. 292) → 16× | ✅ |
| S80 | částka tajná „almost ten years“ | 1/2000 → 11/2009 = 9 let 10 měsíců | **opraveno** z „nine years“ |

## Tvrzení

| scéna | tvrzení | zdroj | závěr |
|---|---|---|---|
| S01 | 1982 si kupující IBM PC volil systém | PC Magazine 6/1982 (Edlin, „CP/M Arrives“): CP/M-86 pro IBM PC uveden 5. 4. 1982 — archive.org/details/PC-Mag-1982-06 | ✅ |
| S02 | PC DOS 40 $, CP/M-86 240 $ | PC Mag 6/1982; PC Mag 2/1983 („CP/M-86 Price Plunges to $60“) — archive.org/details/PC-Mag-1983-02 | ✅ IBM prodávalo i UCSD p-System, volby byly **tři** → **opraveno** „The other“ na „Another“. Původní ceník IBM z 8/1981 nedohledán |
| S03 | jádro napsal z velké části jeden inženýr malé firmy v Seattlu | Softalk for the IBM PC 3/1983 (Paterson od 4/1980, 86-DOS 12/1980) — landley.net/history/mirror/interviews/softalk.html | ✅ podíl „most of it“ je výklad, ne číslo |
| S04 | CP/M byl standard na business mikropočítačích | 1981 Office Automation Conference Digest: „over 200 manufacturers“ (snippet); BYTE 11/1983: „come to dominate the 8-bit market“ | ✅ |
| S05 | skoro všichni vzali levný | PC Mag 2/1983, průzkum prodejců: 96,3 % PC s PC-DOS, 3,4 % s CP/M-86 nebo Concurrent CP/M-86 | ✅ |
| S06 | MS-DOS na většině IBM-kompatibilních PC přes deset let | Time 10/1991: „operating system of choice for 90 percent of personal computers“ (snippet); DR-DOS 1990–92 5–7 % ([Op.] ~6 %) | ✅ |
| S07 | jeden program naráz, bez ochrany paměti, většina programů v 640 KB | reálný režim 8088 bez ochrany; konvenční paměť | ✅ „most programs“ nechává místo EMS/XMS/extenderům |
| S11 | lepší kompatibilní DOS, který prohrál | DR DOS 5.0 kladně recenzovaný, ~10 % koncem 1990, pak pokles (sekundární, snippet); [Op.] s. 1299 | ✅ |
| S13–S14 | Kildall napsal CP/M v 70. letech, DRI ho licencovala, do 1980 desítky výrobců | IEEE Milestone; „over 200 manufacturers“ (1981) | ✅ „dozens“ je spíš podhodnocené |
| S15 | program pro CP/M běžel na všech | lišily se diskové formáty a řídicí kódy terminálů | **opraveno**: „almost all of them, with little or no change“ |
| S16 | CP/M-86 pro 16bitové čipy Intelu | PC Mag 6/1982; BYTE 11/1983 | ✅ |
| S17 | Concurrent CP/M pro IBM PC, multitasking, přepínání klávesou | reklama DRI v PC Mag 6/1982; InfoWorld 29. 11. 1982 (299 $, snippet); [DRI News] 7/1983 „available now“; Concurrent CP/M 3.1 User's Guide 1/1984 („switch… with the touch of a key“) — bitsavers | rok 1983 je pozdě (prodával se už koncem 1982) → **opraveno** „By early 1983, it was selling…“ |
| S18 | pak spouštěl DOS programy, Concurrent DOS, víceuživatelské verze s terminály | [DRI News] Q1 1984 (3.1 „run applications from either“ CP/M i PC-DOS); Q1 1985 (Concurrent PC DOS od 9/1984, čtyři aplikace, dva hloupé terminály = tři uživatelé); 10/1984 (StarLink, čtyři terminály) | ✅ kompatibilita částečná (PC DOS 1.1, pak 2.0) |
| S20 | Microsoft licencoval Unix od AT&T a prodával Xenix | Version 7 licencována 1978, Xenix ohlášen 25. 8. 1980 (Wikipedia podle Pate 1996, sekundární) | ✅ |
| S21 | Xenix chránil programy navzájem | na 8088 (PC, XT) bez hardwarové ochrany; ochrana až na 286 (PC AT, 1984–85): IBM Systems Journal 1984 (snippet), os2museum.com/wp/ibm-pc-xenix | **opraveno**: „And on the newer PC AT, it could keep them from crashing into each other.“ |
| S22 | na IBM-kompatibilních PC, jeden z nejrozšířenějších Unixů | UNIX Review 7/1985 („most widely installed of the micro operating systems derived from UNIX“); Groff & Weinberg 1988; InfoWorld 6. 6. 1988: 250–300 tis. prodaných kusů podle SCO; EDP In-depth 1987: 95 % instalací na IBM PC a kompatibilních (vše snippety) | ✅ |
| S23 | Microsoft „owned“ oba systémy | Unix byl licencovaný od AT&T | **opraveno** na „sold“ |
| S25, S27 | 8088; nejlevnější model 16 KB | IBM 5150 Technical Reference 8/1981: „The heart of the System Board is the Intel 8088“, „A minimum system would have 16 KB“ — lo-tech.co.uk | ✅ |
| S26 | čip nedokázal oddělit programy | reálný režim bez ochrany, ochrana od 80286 (sekundární; Intelův manuál neověřen) | ✅ |
| S29 | programy „skipped DOS entirely“ | PCW 8/1985: 1-2-3 a Flight Simulator píšou přímo na obrazovku a čtou klávesnici; soubory ale přes DOS | **opraveno**: „went around DOS“ |
| S30 | bylo to rychlé | PC Tech Journal 3/1985: 1-2-3 „avoids using any IBM BIOS or DOS facilities. The result is a very peppy performance.“ | ✅ |
| S31–S33 | IBM šlo napřed do DRI, dohoda nevznikla, důvody sporné; Microsoft OS neměl | [CHM]: IBM přišlo do Microsoftu nejdřív kvůli BASICu a Gates je poslal do DRI; neshoda o licenčních podmínkách vs. NDA a „went flying“ | **opraveno**: „For the operating system, it went to Digital Research first.“ |
| S34–S35 | Tim Paterson, SCP, OS pro 8086, QDOS = Quick and Dirty | Paterson, „Design of DOS“ (2007); Softalk 3/1983 („QDOS 0.10, for quick and dirty“) | ✅ |
| S36 | QDOS „closely followed the way CP/M worked“ | Paterson, BYTE 6/1983: „primary design requirement… CP/M-80 translation compatibility“; stejné API, jiná vnitřní implementace i souborový systém | **opraveno**: „Programs talked to it the same way they talked to CP/M“ |
| S37–S38 | licence 12/1980 za 25 000 $, odkup 7/1981 za dalších 50 000 $ | [CHM] (Shustek); Softalk 3/1983: majetkem Microsoftu od 27. 7. 1981 | ✅ částky jen sekundárně (smlouva ani spis SCP v. Microsoft nedohledány) |
| S38 | „a month before the PC went on sale“ | ohlášeno 12. 8. 1981 (16 dní po odkupu), dodávky od října | **opraveno**: „just weeks before IBM unveiled the PC“ |
| S39–S40 | Kildall hrozil IBM žalobou, IBM nabídlo i CP/M-86 | [CHM]; Wikipedia *CP/M* (výměnou za vzdání se nároků) | ✅ |
| S42 | kdo stanovil cenu 240 $, je sporné | [CHM] „IBM priced“ vs DRI požadovala vysoký poplatek (Wikipedia) | ✅ primární zdroj ani pro jednu stranu |
| S43 | Microsoft mohl systém licencovat dalším výrobcům | [CHM]: „non-exclusive license to IBM as PC DOS“ | ✅ |
| S44 | 1983 Compaq, pak desítky dalších | Compaq Portable ohlášen 11/1982, dodáván od 3/1983 (CHM Revolution) | ✅ scénář netvrdí „první“ (Columbia MPC 1600 už 6/1982) |
| S47 | 1-2-3 v roce 1983, firmy kupovaly PC kvůli němu | vydán 26. 1. 1983; „killer app“ (Wikipedia podle InfoWorld 1984) | ✅ jen sekundárně |
| S48 | rychlý zčásti proto, že na obrazovku psal rovnou do videopaměti | PC Tech Journal 3/1985; PCW 8/1985 | ✅ |
| S49 | fungoval jen na strojích přesně jako IBM PC | Creative Computing 12/1984: „de facto standard of IBM PC compatibility is running Lotus 1-2-3“; Lotus ale prodával samostatné verze pro DEC Rainbow, TI Professional, Tandy 2000 aj. | **opraveno**: „So the PC version only worked properly…“ |
| S50–S51 | 1-2-3 a Flight Simulator jako nejtvrdší test; když běží, běží skoro všechno | Creative Computing 12/1984 i 9/1985; APC 4/1984; BYTE 11/1984 (Pournelle); PC Mag 29. 10. 1985; reklama v BYTE 1/1986: „Even the acid tests — Lotus 1-2-3 and Flight Simulator“ | ✅ článek PC World 1984 citovaný ChatGPT nedohledán, tvrzení stojí na ostatních |
| S55 | Concurrent DOS žongloval programy, Xenix obsloužil kancelář | PC Tech Journal 3/1985 (čtyři okna, tři uživatelé); BYTE 1/1986 (Pournelle s 1-2-3 a dalšími pěti programy); Popular Computing 12/1984 (Xenix na AT + dva terminály) | ✅ „a whole office“ = malá kancelář |
| S56 | jiný systém nespustí všechno, hlavně programy psané přímo na hardware | PC Tech Journal 3/1985: „a large set of IBM DOS software is not compatible with C/PC-DOS“, okna se při přímém zápisu do videopaměti rozbijí | **zmírněno**: „couldn't promise to run everything… Especially…“ (Concurrent DOS 1-2-3 spouštěl) |
| S57 | Microsoft se v roce 1987 stáhl z Xenixu ve prospěch partnera | tisková zpráva AT&T/Microsoft 19. 2. 1987 (Xenix sloučit do System V/386); Microsoft 24. 11. 1997 („give up its leadership position with XENIX“); Microsoft/SCO 15. 2. 1989 (spoluvývoj do 1988, podíl pod 20 % až 1989) — tech-insider.org přes web.archive.org; news.microsoft.com | **zpřesněno**: „By 1987, it had agreed to fold Xenix into AT&T's own Unix, and left the selling to a partner company.“ Netvrdit převod SCO v roce 1987 (Wikipedia plete 1987 a 1989) |
| S60–S61 | 1988 vlastní DOS DRI kompatibilní s MS-DOS | [Op.] s. 1298: „In May of 1988, DRI launched DR DOS 3.31“ | ✅ |
| S62 | název | dobově **„DR DOS“** bez spojovníku (spojovník až u Caldery 7.0x) | ✅ v hlasu jedno; **na obrazovce psát „DR DOS“** |
| S63 | skoro každý DOS program běžel | [Op.] s. 1299, interní e-mail Microsoftu: „DR DOS 5.0 runs every DOS app I know.“ | ✅ |
| S64–S66 | DR DOS 5.0 (1990) se přesune z 640 KB, MS-DOS 4 ne | [Op.] s. 1298–99: červenec 1990; DDJ 8/1990 (OS, TSR, buffery a ovladače do horní paměti); MS-DOS to umí až od 5.0 (TidBITS 17. 6. 1991; UPI 11. 6. 1991) | ✅ |
| S67 | recenzentům se líbil; někteří výrobci ho dodávali | [Op.] s. 1299 (recenze, ceny); 3.31–3.35 jen pro OEM už od 1988 | **opraveno** „started shipping“ → „shipped“ |
| S69 | Microsoft ohlásil MS-DOS 5, vyšel 6/1991 | vydání UPI 11. 6. 1991 ✅; ohlašování OEM od **dubna 1990**, tedy ještě před DR DOS 5 (tvrzení Caldery shrnuté v [Op.] s. 1299–1300; e-mail 5/1990 v The Register) | **opraveno** pořadí: „as DR-DOS 5 was arriving, Microsoft started telling PC makers that MS-DOS 5 was coming… It didn't ship until June 1991.“ |
| S70–S71 | od 1988 licence za každý počítač, s DR DOS se platilo dvakrát | [CIS] s. 4: „Beginning in 1988, and continuing until July 15, 1994… whether… with a Microsoft operating system or a non-Microsoft operating system“; pozn. 3: podíl 20 % (FY1989) → 60 % (FY1993); [Op.] s. 1299 | ✅ |
| S70b | proč výrobci licenci brali: MS-DOS museli nabízet, nízké marže; podle několika manažerů jediná licence, která se vyplatila | Žaloba DOJ 1994 odst. 20 (Federal Register 19. 8. 1994, govinfo 94-20216): „OEMs believe that they must offer MS-DOS and Windows“, „Profit margins… are very thin“; [Op.] s. 1299–1301: „several OEM executives who testified that even slight price differentials… meant that only the per processor license was financially viable“. Protistrana tamtéž: rozdíl „relatively minor“, výrobci „free to depart“ | ✅ jako svědectví, ne zjištění soudu |
| S73 | koncem 1991 testovací verze Windows 3.1 se skrytou kontrolou | [DDJ]: build 61 z 20. 12. 1991, build 3.10.068 z 21. 1. 1992; beta na 12 000 míst ([Op.] s. 1319) | ✅ |
| S74 | znění hlášky | [DDJ]: „Non-Fatal error detected: error #2726 / Please contact Windows 3.1 beta support / Press ENTER to exit or C to continue“ (WIN.COM; SETUP, HIMEM aj. jiná čísla) | ✅ **na obrazovku přesně „Non-Fatal error detected: error #2726“** |
| S75 | nehlásila skutečnou chybu, kontrolovala MS-DOS | [Op.] s. 1318; [DDJ]: „the only ‚error‘ is that the user is running Windows on someone else's version of DOS“ | ✅ |
| S76 | ve finální verzi kód zůstal a běžel, varování vypnuté | [DDJ]: „present in the retail release, albeit in quiescent form, and executes every time you run Windows 3.1“; řídicí bajt 0 | ✅ doplněno „and still ran“ |
| S77–S78 | e-maily u soudu; Silverberg: „feel uncomfortable… suspect that the problem is DR-DOS“ | [Op.] s. 1319 (Pl.'s Ex. 278), doslova: „what the guy is supposed to do is feel uncomfortable, and when he has bugs, suspect that the problem is dr-dos and then go out to buy ms-dos.“ Datum 10. 2. 1992 a funkce „Vice President, Personal Systems“ podle podání Caldery | ✅ citované úseky sedí; **opraveno** na „One Microsoft vice president“ |
| S79 | Novell koupil DRI; 1996 žaloba nového vlastníka | [Op.] s. 1301 (ohlášeno 17. 7. 1991), s. 1305 (Caldera koupila DRI 23. 7. 1996); žaloba podána den poté (The Register 11. 1. 2000) | ✅ |
| S80 | vyrovnání 2000, žádný verdikt, ~280 mil. $ | The Register 11. 1. 2000 (soud měl začít 1. 2.); rozhodnutí 1999 byla jen o návrzích na zkrácené řízení; 280 mil. $ z podání Microsoftu v *Novell v. Microsoft*, Groklaw 20. 11. 2009 přes Techrights | ✅ primární podání z 2009 neviděno |
| S81 | Windows 95 s DOSem uvnitř, trh samostatného DOSu zanikl | [Op.] s. 1304–05; ale PC DOS 7 (1995) a OpenDOS / DR-DOS 7.0x (1997–98) se dál prodávaly | **opraveno**: „had all but gone“ |
| S85 | lepší DOS „that ran every one of those programs“ | rozpor se S63 | **opraveno**: „almost all of those programs“ |
| S86 | „wasn't the software. It was the deals.“ | třetí zeď (S72–S76) byla kontrola ve Windows, tedy software | **opraveno**: „wasn't MS-DOS itself. It was the deals, and Windows.“ |
| S87–S88 | DR DOS dostal programy, ne dost distribuce přes výrobce | [Op.] s. 1299 (~6 % světově) a s. 1299–1301 (licence za procesor) | ✅ |

## Nedohledáno

- Původní ohlášení IBM a ceník z 8/1981; ceny 40/240 $ stojí na PC Magazine 1982–83.
- Brožura DRI z roku 1987 o „až šesti uživatelích“ (ChatGPT); od DRI doloženi tři uživatelé a StarLink se čtyřmi terminály.
- Číslo „~250 000 instalací“ z Microsoft Systems Journal 1988 (ChatGPT); nejbližší je InfoWorld 6/1988, 250–300 tis. **prodaných** kusů.
- Článek PC World 1984 o testu Lotusem a Flight Simulatorem (ChatGPT); tvrzení doloženo pěti jinými dobovými zdroji.
- Primární doklad částek 25 000 / 50 000 $ (smlouva, spis SCP v. Microsoft).
- Kdo stanovil cenu 240 $ — proto S42 zůstává jako „argued about“.
- Přesné datum, kdy Microsoft začal ohlašovat MS-DOS 5 (jen tvrzení Caldery a e-mail 5/1990).
- Které firmy dodávaly DR DOS 5.0 (jen slabý doklad: Highscreen/Vobis).
- Primární podání z 2009 s částkou 280 mil. $.
- Snippety Google Books (označené výš) šly přečíst jen jako úryvek z vyhledávání.
