# 182 — fact check

Ověřeno 2026-12-02 proti `script.md` (= `script 0.6.md`, 73 scén).
Značky: **[P]** primární zdroj, **[S]** sekundární, **[V]** vlastní
úvaha nebo výpočet. Čísla v hranatých závorkách odkazují na seznam
zdrojů na konci. Podrobnosti ke zdrojům a doslovné citace jsou
v `research.md`.

**Souhrn: ❌ 0 (po opravách), ⚠️ 6 opraveno ve v0.6, 2 výhrady ponechány.**

Co factcheck změnil ve scénáři (v0.5 → v0.6):

| scéna | bylo | je | proč |
|---|---|---|---|
| S18 | *Very low frequency radio.* | *Low frequency radio.* | SLFCS vysílal v pásmu **14–60 kHz**, tedy VLF i LF [13]. Název systému je *Survivable **Low** Frequency*. |
| S20 | *the launch keys were kept in a box* | *the launch key was kept in a box* | 60 Minutes: *„three switches and a key, which is kept in this strongbox with two locks on it“* [3] |
| S29 | *and nothing happening / that shouldn't have.* | *and not a single launch / that shouldn't have happened.* | V S32–S40 video samo líčí dvě věci, které se stát neměly (2010, 1980). Pravdivé a s pokračováním slučitelné je jen to, že **nedošlo k žádnému neoprávněnému odpalu**. |
| S39 | *Bomber crews ran to their aircraft* | *Bomber crews were sent to their aircraft* | Senát: *„directed all alert crews to move to the alert aircraft and start their engines“* [6]; že běžely, nikde nestojí |
| S52 | *the officers in Wyoming said* | *an officer in Wyoming said* | Výrok pronesl jediný důstojník, plk. Carl Jones [3]. |
| S63 | *And only the storage was new.* | *And the main change was the storage.* | Rossi 2019 potvrdil i *„recent enhancements to enable speed or connectivity“* [4]. Tvrzení „jen úložiště“ tedy neplatí. |

**Ponechané výhrady:**

- **S62 *„Nobody has publicly explained why.“*** Jde o negativní tvrzení,
  doložit ho jde jen tím, že se nic nenašlo. Prohledáno: GAO-16-468,
  GAO-19-471 (SACCS v něm není), blog GAO 2019, C4ISRNet 2019 (Rossi
  a James *„declined to comment“*) a tisk 2016–2020 (NPR, Quartz, Sophos,
  Register, Engadget, PC Gamer, Washington Times, PBS, Fox, Gizmodo).
  Oficiální důvod zpoždění nikde. **Ponecháno**; kdyby to někdo
  v komentářích vyvrátil, náhradní znění je *„The Pentagon never gave
  a detailed public explanation.“*
- **S49 Rossi *„You can't hack something that doesn't have an IP
  address.“*** Výrok je doložený doslova [4], ale technicky sporný
  (izolovaný systém jde napadnout fyzicky, viz Stuxnet [S, Sophos]).
  Ve scénáři zazní jako **postoj provozovatele** a S50 ho hned zmírňuje
  na *„far fewer ways in“*. Ve storyboardu systém **neukazovat jako
  nedobytnou pevnost**.

---

## S01–S09 — háček

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01 | eight-inch floppy; IBM started selling them in 1971 | [P] IBM: *„IBM began selling floppy disk drives in 1971“*; CHM: mechanika 23FD, 1971 [9] | ✅ |
| S01 | The first ones held about eighty kilobytes | [P] CHM: 80 KB, *„approximately 3,000 punched cards“* [9]; GAO-16-696T pozn. 21: *„holds 80 kilobytes“* [2]. Formulace *the first ones* záměrně netvrdí kapacitu disket SACCS (ta je NEOVĚŘENÁ). | ✅ |
| S01 | less than a single small photo on your phone | [V] fotka z telefonu (12 MPx JPEG) má 2–5 MB, i zmenšená na 1 MPx kolem 200–400 KB, tedy víc než 80 KB | ✅ |
| S02 | until June 2019 disks like this were part of one of the systems that carry an order from the President | [P] C4ISRNet: SACCS *„has dumped the floppy disk… this past June“*; *„one of the many old, duplicative systems… to send emergency action messages from nuclear command centers to forces in the field“* [4]. GAO: *„8-inch floppy disks“* [1] | ✅ |
| S03 | 2014, 60 Minutes filmed one of those computers, seventy feet underground in Wyoming, launch control centre | [P] CBS, *America's Missile Fields*, 27. 4. 2014, F.E. Warren AFB: *„capsules 70 feet underground“*; *„one of the computers that would receive a launch order from the president. It uses floppy disks!“* [3] | ✅ |
| S04 | an officer on duty, twenty-three; „I had never seen one of these until I got down in missiles“ | [P] Dana Meyers, 23, citace doslova [3] | ✅ |
| S05 | Two years later a government report put the age at fifty-three; IBM computer from the 1970s; assembly | [P] GAO-16-468 (květen 2016), s. 60: *Age 53 years*; *„IBM Series/1 Computer, which is a 1970s computing system, and written in assembly language code“* [1] | ✅ |
| S06 | replacement parts difficult to find, now obsolete | [P] doslova GAO-16-468, s. 60 [1] | ✅ |
| S07 | supposed to go by the end of 2017 | [S→P] mluvčí Pentagonu přes NPR: *„scheduled to be replaced with Secure Digital devices by the end of 2017“* [5]; GAO: *„fourth quarter of fiscal year 2017“* [1] | ✅ |
| S08 | They went in June 2019 | [P] C4ISRNet 17. 10. 2019 [4] | ✅ |
| S09 | kind of disk from 1971 | viz S01 | ✅ |

## S10–S13 — „it still works“

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S10 | in 2016 a Pentagon spokesperson: „This system remains in use because, in short, it still works.“ | [S] NPR 26. 5. 2016 (Lt. Col. Valerie Henderson, e-mailem) [5]; Quartz téhož dne připisuje větu Lt. Col. Jamesi Brindleovi. Výrok je doložený dvakrát, autor je sporný, proto obecné *a Pentagon spokesperson*. | ✅ |
| S11–S13 | výkladové věty | rámec, ne tvrzení | ✅ |

## S14–S22 — co diskety nedělaly

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S14 | headlines made it sound as if missiles were launched from a floppy disk | [S] Defense Systems 2014: *„they can also be used to launch intercontinental ballistic missiles“*; titulky 2016 typu „nuclear arsenal runs on floppy disks“ | ✅ |
| S15 | main function: sending and receiving emergency action messages to nuclear forces | [P] GAO-16-468, doslova *„primary function is to send and receive emergency action messages to nuclear forces“* [1] | ✅ |
| S16 | EAM je cesta rozkazu shora k posádkám, i rozkazu k odpalu | [P] CBS: počítač *„that would receive a launch order from the president“* [3]; T.O. 21M-LGM30F-1-22: EAM v rámci EWO komunikace [7] | ✅ |
| S17 | systém nebyl nikdy jedinou cestou; 1995 Air Force manual lists six ways | [P] T.O. 21M-LGM30F-1-22, Change 14 (21. 11. 1995), s. 1-2: PAS, SACDIN, SLFCS, AFSATCOM, ISST, UHF hlas, tedy **šest** [7]; C4ISRNet: *„one of the many old, duplicative systems“* [4] | ✅ |
| S18 | voice line with loudspeakers; digital landline; low frequency radio; two satellite systems; ordinary voice radio | [P] T.O.: PAS = hlasový okruh s reproduktory, SACDIN = *„landline digital communications system“*, AFSATCOM + ISST, UHF hlas [7]; SLFCS 14–60 kHz [13] | ✅ (v0.6: *Low* místo *Very low*) |
| S19 | a message alone launches nothing; crew has to confirm it's genuine | [P, NPS] *„an Emergency Action Messages (EAM) would have come over the SAC radio with a message that the crew had to authenticate“* [11]; AFGSC 2021: *„various codes that have to be inserted and verified“* [12]; CBS: *„enable codes that we need in order to get the missile ready for launching“* [3] | ✅ |
| S19 | one launch centre can't do it alone | [P] Daniel Sharp v CBS: *„And one capsule by themselves can't do it alone.“* [3] | ✅ |
| S20 | launch key in a box with two locks; each officer knew one combination | [P] CBS: *„a key, which is kept in this strongbox with two locks on it. Demerath has one combination, Meyers has the other.“* [3] | ✅ (v0.6: jednotné číslo) |
| S21 | „Even though we trust each other, we don't trust each other.“ | [P] Chaz Demerath, doslova [3] | ✅ |

## S23–S30 — always/never

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S23–S24 | DoD sums up the goal: „A nuclear weapon must always detonate…“ | [P] Nuclear Matters Handbook 2020 [Revised], kap. 8, doslova [8] | ✅ |
| S25 | political scientist Peter Feaver called this the always-never dilemma | [S] Feaver, *Guarding the Guardians* (1992), s. 12–15, a *International Security* 17/3 (1992/93), s. 163, podle Arceneaux (OSU 2021) a Syracuse (2015). Pojem se mu připisuje běžně; doslovná Feaverova věta se ve scénáři **necituje** | ✅ |
| S26–S28 | každý zámek je další věc, která může selhat; dva druhy selhání; nejde plně otestovat skutečné použití | [V] logický rozbor citace z S24; S28 výslovně uznává testy, cvičení a simulace | ✅ |
| S29 | decades of messages delivered, exercises passed, not a single launch that shouldn't have happened | [V] USA nikdy neodpálily jadernou zbraň bez rozkazu (obecně známé, žádný opačný případ se neví) | ✅ (v0.6) |
| S30 | systém, který to dělá padesát let | [P] SACCS: start 1963, věk 53 let v r. 2016 [1] | ✅ |

## S31–S41 — nebezpečí je změna

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S32 | říjen 2010, raketová základna ve Wyomingu, posádky ztratily kontakt s padesáti raketami | [P] DoD/DVIDS 27. 10. 2010 [10]; CBS (Weinstein): *„we lost status monitoring of 50 missiles“* [3]. 23. 10. 2010, 319th Missile Squadron, F.E. Warren AFB | ✅ |
| S33 | nearly an hour; couldn't monitor them | [P] Weinstein: *„A little under an hour, but an hour.“* [3]; DoD 2010 původně *„nearly 45 minutes“*, Air Force Times 59 min [S] | ✅ |
| S33 | one ninth of the entire Minuteman fleet | [S] AP 2013: *„one-ninth of the entire Minuteman 3 missile fleet“* [14]; [V] 50 / 450 = 1/9 | ✅ |
| S34 | single replacement circuit card, not fully seated, short by one eighth of an inch | [S, citace vyšetřovací zprávy z 15. 11. 2010] AP: *„a single replacement circuit card… was one-eighth of an inch from being fully seated“* [14] | ✅ |
| S35 | About three millimetres | [V] 1/8 palce = 3,175 mm | ✅ |
| S36 | the same kind of fault had turned up in 1998 | [S] AP: *„This scenario sounded very familiar“*, stejná vada v roce 1998, doporučení tehdy nezavedena [14] | ✅ |
| S37 | A maintenance mistake | [V] příčina byla nedosednutá karta po výměně, tedy chyba při údržbě [14] | ✅ |
| S38 | červen 1980, varovný displej SAC ukázal dvě rakety z ponorek letící na USA, pak víc | [P] Senát 1980: *„On June 3, 1980 at approximately 2:26 a.m.… the SAC command post display system indicated that two SLBMs had been launched toward the United States. Eighteen seconds later… an increased number“* [6] | ✅ |
| S39 | bomber crews were sent to their aircraft and started the engines | [P] Senát: *„directed all alert crews to move to the alert aircraft and start their engines“* [6] | ✅ (v0.6) |
| S40 | one faulty chip in a communications device; zeros filled with the number two | [P] Senát: *„a faulty integrated circuit in a communications multiplexer“*; *„fill some of those zeros with the number 2“* [6] | ✅ |
| S41 | A part reported to cost forty-six cents | [S] NSArchive EBB 371: *„According to the Pentagon, what caused the malfunctions in June 1980 was a failed 46¢ micro-electronic integrated circuit“* [15]. V senátní zprávě cena **není**, proto *reported to*. | ✅ |

## S42–S50 — proč nevyměnit

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S43 | Pentagon rules: equipment must be certified before it's used with nuclear weapons | [P] DoDI 3150.02 (17. 12. 2024), odst. i: *„Procedures, personnel, equipment, software, facilities, and organizations will be certified through a formal process before conducting nuclear operations“* [16]; dřív DoD 3150.2-M (1996) obdobně | ✅ |
| S43 | prokázat i všechno, co nová součástka nikdy neudělá | [P] AFMAN 91-119, definice NSCCA: nezávislá analýza, *„to ensure critical software does not contain improper design… that could contribute to: Unauthorized or inadvertent authorization, prearming, arming, or launching“*; 3.15 *„Verify that unnecessary functionality/access is disabled or removed“* [17]. Pro hardware [V]: čtyři standardy DoD jsou zákazové (*prevent… inadvertent… launching*) [16] | ✅ |
| S45 | assembly, low-level language tied to one particular kind of computer | [P] GAO-16-468, pozn. 14: *„typically able to run only on the make of computer for which they are originally developed“* [1] | ✅ |
| S46 | nový hardware → software se možná musí přepsat, otestovat, certifikovat | [V] z S45 a S43; *may* | ✅ |
| S48 | in 2019 the commander of the unit that runs the system | [P] Lt. Col. Jason Rossi, velitel 595th Strategic Communications Squadron; *„the 595th is charged with upkeeping SACCS and ensuring its day-to-day operations“* [4] | ✅ |
| S49 | „It's the age that provides that security. You can't hack something that doesn't have an IP address.“ | [P] doslova [4] | ✅ (výhrada viz souhrn) |
| S50 | systém odříznutý od internetu má mnohem méně cest dovnitř zvenčí | [P] CBS, Weinstein: *„We're not up on the Internet.“* [3]; [V] *far fewer*, ne *none* | ✅ |

## S51–S57 — cena starého

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S52 | 2014, an officer in Wyoming: many parts in the capsule weren't made any more | [P] Col. Carl Jones (CBS, F.E. Warren): *„Many things in the capsule, in the equipment building, aren't manufactured anymore.“* [3] | ✅ (v0.6) |
| S53 | had to have a new one made, then find out whether it worked | [P] Jones: *„we have to figure out a way to manufacture that piece, and see if the new piece will work“* [3] | ✅ |
| S54 | workshop: broken boards aren't thrown away, repaired by hand down to single components | [P] C4ISRNet: Robert Norman *„repairing them down to component level“*; hodiny pod mikroskopem [4] | ✅ |
| S55 | „It's not sexy work… soldering irons and micro-miniature microscopes.“ the commander said | [P] Rossi doslova [4] | ✅ |
| S56 | výcvik trvá dlouho; mladí letci nic podobného neviděli | [P] SrA Aaron Mentch: *„A lot of young folks aren't exposed to this kind of system and it usually takes quite some time for everyone to get trained up“* [4] | ✅ |
| S57 | každá oprava je malá změna | [V] úvaha | ✅ |

## S58–S65 — výměna

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S58 | by 2016: swap floppies for secure digital cards by end of 2017 | [P] GAO: *„replace the floppy disks with secure digital cards… fourth quarter of fiscal year 2017“* [1]; mluvčí: *„by the end of 2017“* [5] | ✅ |
| S59 | replace the whole system by 2020 for sixty million dollars | [P] GAO: *„$60 million full system replacement which is scheduled to be completed in fiscal year 2020“* [1] | ✅ |
| S60 | výměna mechaniky je v kanceláři na odpoledne | [V] přirovnání | ✅ |
| S61 | June 2019, about a year and a half late | [V] konec kalendářního 2017 → červen 2019 = 18 měsíců. Proti konci FY2017 (30. 9. 2017) by to bylo 21 měsíců; scénář cituje slib mluvčí (*end of 2017*), viz rozhodnutí v `notes.md` | ✅ |
| S62 | Nobody has publicly explained why | viz souhrn, nic nenalezeno | ✅ s výhradou |
| S63 | „highly secure solid state digital storage solution“; hardware stayed decades old | [P] C4ISRNet doslova; *„While SACC's hardware is decades old“* [4] | ✅ (v0.6: *the main change*) |
| S64 | software keep updating by young Air Force programmers, including screens launch crews see | [P] C4ISRNet: *„its software is constantly refreshed by young Air Force programmers… Most work on the software and interfaces seen by end-users like intercontinental ballistic missile launch crews“* [4] | ✅ |

## S66–S73 — Sentinel a závěr

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S66 | Minuteman III entered service in 1970; may stay until 2050 | [P] CRS IF11681 (4. 3. 2026): *„entered the force in 1970“*; *„may operate the MMIII through 2050“* [18] | ✅ |
| S67 | 2024: estimated cost jumped 81 % to about $140 billion, at 2020 prices | [P] DoD 8. 7. 2024: *„$140.9 billion, an increase of 81 percent compared to estimates at the program's previous Milestone B decision in September 2020“* [19]. Cenová základna: MSAR Dec 2023 uvádí Milestone B *„Base Year: 2020… Total Acquisition 77,740.7“* mil. $ [20]; [V] 140,9 / 77,74 = 1,81, tedy tytéž dolary roku 2020. Arms Control Association: *„$141 billion in 2020 dollars“* [S] | ✅ |
| S68 | most of the extra cost was the ground part: silos, launch centres, everything that connects them | [P] DoD: *„the majority of the cost growth is in Sentinel's command and launch segment, which includes the launch facilities, launch centers, and the process… to execute the conversion“* [19]; Hunter na brífinku: *„the vast majority of this cost growth… is in the ground segment“*. Kabeláž zmíněná na brífinku a v tisku (*„thousands of miles of modern fiber-optic networks“*) [S] | ✅ |
| S69–S73 | závěr, otázka do komentářů | úvaha, ne tvrzení | ✅ |

---

## Zdroje

1. GAO-16-468, *Federal Agencies Need to Address Aging Legacy Systems*, květen 2016, App. V s. 60–61, pozn. 14. Wayback: https://web.archive.org/web/20160602113649/http://www.gao.gov/assets/680/677436.pdf [P]
2. GAO-16-696T, svědectví D. Pownera, 25. 5. 2016, pozn. 21. https://www.gao.gov/assets/gao-16-696t.pdf [P]
3. CBS 60 Minutes, *America's Missile Fields*, 27. 4. 2014, přepis: https://www.cbsnews.com/news/whos-minding-the-nuclear-weapons/ [P]
4. V. Insinna, C4ISRNet/Defense News, 17. 10. 2019: https://www.c4isrnet.com/air/2019/10/17/the-us-nuclear-forces-dr-strangelove-era-messaging-system-finally-got-rid-of-its-floppy-disks/ [P, rozhovor]
5. NPR, M. Kennedy, 26. 5. 2016: https://www.npr.org/sections/thetwo-way/2016/05/26/479588478/ [S]
6. Senate Armed Services Committee, *Recent False Alerts from the Nation's Missile Attack Warning System*, říjen 1980: https://www.govinfo.gov/content/pkg/CPRT-96SPRT68531O/pdf/CPRT-96SPRT68531O.pdf [P]
7. T.O. 21M-LGM30F-1-22, Change 14, 21. 11. 1995, Section I: http://oscarzero.files.wordpress.com/2013/09/t-o-21m-lgm30f-1-22-21-nov-1995-section-1.pdf [P]
8. Nuclear Matters Handbook 2020 [Revised], kap. 8: https://www.acq.osd.mil/ncbdp/nm/NMHB2020rev/chapters/chapter8.html [P]
9. Computer History Museum: https://www.computerhistory.org/storageengine/floppy-disk-loads-mainframe-computer-data/ ; IBM: https://www.ibm.com/history/floppy-disk [P]
10. DVIDS/AFPS, 27. 10. 2010: https://www.dvidshub.net/news/58942/ [P]
11. National Park Service, Minuteman Missile NHS: https://www.nps.gov/articles/missileers.htm [P, popis období studené války]
12. AFGSC 2021: https://www.afgsc.af.mil/News/Features/Display/Article/2640053/ [P]
13. FAS, SLFCS: https://nuke.fas.org/guide/usa/c3i/slfcs.htm — *„Very Low Frequency/Low Frequency (VLF/LF) (14-60kHz)… for Minuteman and Peacekeeper LCCs“* [S]
14. AP (R. Burns), 2013, citace vyšetřovací zprávy z 15. 11. 2010: https://www.ksl.com/article/28105313 [S]
15. National Security Archive, EBB 371, 1. 3. 2012: https://nsarchive2.gwu.edu/nukevault/ebb371/ [S, opřeno o odtajněné dokumenty]
16. DoDI 3150.02, *DoD Nuclear Weapon Systems Surety Program*, 17. 12. 2024: https://www.esd.whs.mil/Portals/54/Documents/DD/issuances/dodi/315002p.pdf (přes Wayback) [P]
17. AFMAN 91-119, *Safety Requirements for Nuclear Weapon System Software*, 2012 [P]
18. CRS IF11681, 4. 3. 2026: https://www.everycrsreport.com/files/2026-03-04_IF11681_d8263b6c3bf9a1207e2bff005d4cd374db3ebbb3.html [P]
19. DoD/af.mil, 8. 7. 2024, Sentinel Nunn-McCurdy: https://www.af.mil/News/Article-Display/Article/3830205/ (přes Wayback) [P]
20. LGM-35A Sentinel MSAR, Dec 2023: https://www.esd.whs.mil/Portals/54/Documents/FOID/Reading%20Room/Selected_Acquisition_Reports/FY_2023_SARS/LGM-35A_Sentinel_MSAR_Dec_2023.pdf [P]
