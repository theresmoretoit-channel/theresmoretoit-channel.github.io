# 183 — fact check

Ověřeno 2026-12-02 proti `script.md` (draft 0.1 + oprava S46, 51 scén;
po opravách z tohoto fact checku 53 scén). Rešerši dělali tři agenti
paralelně (dějiny PC, PC-98, vnitřek Windows), závěry posoudil hlavní agent.
Značky: **[P]** primární zdroj, **[S]** sekundární, **[V]** vlastní úvaha.

**Souhrn: ❌ 0, ⚠️ 13 opraveno ve scénáři.** Nic nebylo vyloženě špatně;
nejvážnější byly S34 (Vista nedává C: **vždycky**) a S23 (PC-98 dominovalo
jen do poloviny 90. let).

**Pozor na souběh tématu:** Windows Latest vydal 2026-11-15 článek na totéž
téma včetně pointy „Windows to písmeno vlastně nepotřebuje“
(https://www.windowslatest.com/2026/11/15/why-is-your-windows-11-drive-c-and-not-a-blame-floppy-disks-nobody-has-used-in-decades-and-windows-doesnt-even-really-need-the-letter/).
Nečerpali jsme z něj. Naše úhly navíc: DOS kompatibilní od prvního dne
(CP/M), PC-98 jako důkaz konvence, fantomové B:.

## Dějiny

| scéna | tvrzení | závěr | doklad |
|---|---|---|---|
| S03 | IBM PC 1981 bez pevného disku | ✅ | tisková zpráva IBM 12. 8. 1981 [P]: kazetová, jedno- a dvoudisketová sestava, o pevném disku nic. https://dssresources.com/news/1505.php |
| S03 | „Everything lived on floppies“ | ⚠️ → „Programs and files lived on floppy disks“ | nejlevnější model jen s kazetou [P, tamtéž] |
| S04 | dvě mechaniky A, B; program/data, kopírování | ✅ | tamtéž; DOS 1.0 podporuje A:–D: https://www.pagetable.com/?p=184 [S] |
| S05 | XT 1983, 10 MB disk | ✅ | uveden 8. 3. 1983 s PC DOS 2.0 [S] https://en.wikipedia.org/wiki/IBM_Personal_Computer_XT ; https://www.os2museum.com/wp/?p=630 |
| S05 | **nové:** základní XT jen jedna disketa, B: fantomové jméno téže mechaniky, DOS si řekne o výměnu disket (v 0.3 „The basic XT“ místo nedoloženého „Most XTs“) | ✅ přidáno | základní 5160-087 „one 360 KB floppy drive“; „drive B: will be assigned to a phantom floppy drive mapped to the same physical drive“ [S] https://en.wikipedia.org/wiki/Drive_letter_assignment |
| S08 | diskety mizí z nových počítačů | ⚠️ → „started disappearing from new PCs… back in 2003“ (rok místo „před dvaceti lety“ kvůli evergreen; u PC začal Dell 2/2003, iMac 1998 je Mac) | iMac 1998; Dell volitelná 2/2003, Dell/HP/Sun 3/2003 [S] https://www.eweek.com/pc-hardware/dell-to-the-floppy-your-days-are-numbered/ |
| S11 | Kildall 1974, 8080, CP/M | ✅ | Computer History Museum [S] https://computerhistory.org/blog/gary-kildall-40th-anniversary-of-the-birth-of-the-pc-operating-system/ |
| S12 | písmena A, B…, `A:` přepne disk | ✅ | manuál CP/M 2.2 [P]: „labeled A through P“ https://cpm.retropc.se/cpm/manuals/archive/cpm22htm/ch1.html |
| — | odkud CP/M písmena má (DEC TOPS-10?) | nedoloženo → **do videa nedávat** | jediný zdroj je mrtvý odkaz |
| S13 | standard pro business mikropočítače | ✅ | CHM: „offered by most early personal computer manufacturers“ |
| S13 | „thousands of programs“ koncem 70. let | ⚠️ → „a large library of programs grew up around it“ | „thousands“ doložené až kolem 1981 (Xerox 820) |
| S14 | Paterson, SCP, 1980, 8086 | ⚠️ deska nebyla „new“ (prodej od 11/1979) → v 0.2 jen „for the 8086“ | https://en.wikipedia.org/wiki/86-DOS [S] |
| S14 | CP/M-86 nebylo hotové | ✅ → „was running late“ | slíbeno na konec 1979, vyšlo počátkem 1981; Paterson (Softalk): „I was waiting for Digital to come out with CP/M-86“ https://landley.net/history/mirror/interviews/softalk.html |
| S15 | napsal ho za pár měsíců | ✅ → „about four months“ | duben 1980 začátek, srpen 0.11 (Softalk) |
| S15 | úmyslně jako CP/M kvůli přenosu programů | ✅ | Paterson, BYTE 6/1983 [P]: „The primary design requirement of MS-DOS was CP/M-80 translation compatibility.“ https://lo-tech.co.uk/wiki/An_Inside_Look_at_MS-DOS . **Neříkat, že kopíroval kód** — Paterson to popírá. |
| S16 | QDOS = Quick and Dirty OS | ✅ + doplněno „went on sale as 86-DOS“ | Softalk: „QDOS 0.10 (for quick and dirty)“ |
| S17 | Microsoft koupil → MS-DOS; IBM 1981 | ⚠️ → „IBM offered it… as PC DOS“ | licence 12/1980, koupě 27. 7. 1981 za 50 000 $; IBM ho prodávalo samostatně jako PC DOS 1.0 vedle CP/M-86 a p-System [S] https://www.theregister.com/2011/07/27/ms_dos_turns_30/ |
| S19 | Unix „early 1970s“ | ⚠️ → „in 1969“ | Ritchie [P]: „Unix was born in 1969“ https://pdos.csail.mit.edu/6.828/2005/readings/ritchie79evolution.html |
| S20 | jeden strom, disk připojený dovnitř | ✅ | Ritchie & Thompson, CACM 1974, §3.4 [P]: „mount replaces a leaf of the hierarchy tree… by a whole new subtree“ https://pdos.csail.mit.edu/6.1810/2004/readings/ritchie74unix.pdf |

## PC-98

| scéna | tvrzení | závěr | doklad |
|---|---|---|---|
| S23 | dominance „through the 1980s and 1990s“ | ⚠️ → „from the 1980s until the mid-1990s“ | 90 % v 1987, >60 % v 1991, 1997 jen 30–50 %; 1997 NEC přešel na PC98-NX (PC/AT) [S] https://ja.wikipedia.org/wiki/PC-9800シリーズ |
| S23 | vlastní MS-DOS a později Windows | ✅ | Windows 3.x/95/98/NT/2000 pro PC-98, manuály NEC [P] |
| S24 | **startovací disk = A:** | ✅ s upřesněním | **oficiální účet NEC, 21. 11. 2016** [P]: „PC-98シリーズは、起動したドライブがAドライブになるという仕様でした“ (ITmedia https://nlab.itmedia.co.jp/nl/articles/1611/22/news058.html). Manuál NEC k Windows 95 (1997–98) [P]: boot z diskety → disketa A:, 1. oddíl disku B:; z disku → Windows na A:, disketa C: https://support.nec-lavie.jp/e-manual/m/dc/re980202/v1/mst/dcrcomn1.pdf |
| S24 | upřesnění | formulace „Start it from the hard disk, and the hard disk was A“ platí pro běžný případ; doslovné „disk, ze kterého startuješ, je A“ neplatí u Windows na 2. oddílu (pak B:) — proto ve scénáři obecné „A wasn't kept for floppies“ |
| S25 | **nové:** až Windows 2000 udělaly i na PC-98 z disku C: — **v 0.3 nahrazeno** bezpečnějším „PC-98 ustoupilo běžným PC koncem 90. let a disk byl i tam C:“ (PC98-NX 1997 = PC/AT kompatibilní, viz S23); tvrzení o Windows 2000 má jen retro zdroje [S], cílené hledání 2026-12-02 nic primárního nenašlo | „Windows2000の通常セットアップ: ハードディスクは C:から始まる“ https://www7b.biglobe.ne.jp/~marimo9821/w2kwxp/w2kdrvletter.html ; Windows NT 4.0 pro PC-98 ještě `A:\WINNT` (manuál NEC [P]) https://support.nec-lavie.jp/e-manual/m/ms/vp3/ss/v1/mst/rsw____1.pdf |

## Windows

| scéna | tvrzení | závěr | doklad |
|---|---|---|---|
| S27 | programy psaly C: natvrdo | ✅, „millions“ ⚠️ → „countless“ | Microsoft shim CorrectFilePaths `C:\windows → %WINDIR%` [P] https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-7/cc766201(v=ws.10) ; Server 2003: „many MS-DOS and Windows programs make references to a specific drive letter“ [P] https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc757491(v=ws.10) ; Raymond Chen 2005 [P] https://devblogs.microsoft.com/oldnewthing/20050328-00/?p=36053 |
| S29 | SystemDrive od počátku 90. let | ⚠️ jen řada NT → „In Windows NT, a setting…“ | KB Q125859 (NT 3.5, 1994) [P] https://jeffpar.github.io/kbarchive/kb/125/Q125859 ; u NT 3.1 nedoloženo; 1994 = „early 1990s“ ✅ |
| S32–33 | XP na D:/E:, Windows si poradí, jiné programy ne | ✅ | „the apps might have trouble running or finding the drive“ [P] https://learn.microsoft.com/en-us/windows-server/storage/disk-management/change-a-drive-letter ; Inside OSD 2007: „third-party applications… may contain hard-coded drive references“ [P] https://learn.microsoft.com/en-us/archive/blogs/inside_osd/why-does-vista-end-up-on-the-d-drive . Konkrétní symptomy (špatné místo instalace, nenajde soubory) jen z fór — jako typické OK |
| S34 | od Visty vždy C: | ⚠️ → „when you install from a disc or USB stick“ | nápověda Visty: z DVD → C:; spuštěno ze stávajících Windows → „next available drive letter“ (citace z fóra) https://neosmart.net/forums/threads/xp-added-to-vista-machine-for-dual-boot.2242/ ; unattend docs: „The Windows partition receives the drive letter C“ [P] https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/ff715763(v=win.10) |
| S36 | A:, B: jdou přiřadit libovolnému disku | ⚠️ → „almost any disk“ | Server 2003 doc [P]: „you can assign drive letters A and B to removable drives, hard disk drives, or mapped network drives“; systémový svazek přejmenovat nejde. Pro Win 10/11 výslovný doc chybí — **chceme-li to ukázat v obraze, vyzkoušet** |
| S37 | Windows drží A/B pro diskety, ostatním dává od C: | ✅ přesně podle Mount Manageru | Mount Manager [P]: floppy od „A“, CD-ROM od „D“, „In all other cases… starts with drive letter 'C'“ https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/mountmgr/ni-mountmgr-ioctl_mountmgr_next_drive_letter |
| S38–39 | NT 1993, od základu nový; vše od XP na NT | ✅ | NT 3.1 RTM 27. 7. 1993 [S] https://www.theregister.com/2013/08/01/windows_nt_anniversary/ |
| S40–42 | `\Device\HarddiskVolume3`, C: je symbolický odkaz, kvůli DOS cestám | ✅ | Jeremy Kuhne (MS), „DOS to NT: A Path's Journey“ [P]: „The entry for C: is found in \GLOBAL?? which symlinks to \Device\HarddiskVolume4“ https://learn.microsoft.com/en-us/archive/blogs/jeremykuhne/dos-to-nt-a-paths-journey ; „An MS-DOS device name is a symbolic link in the object manager“, potřeba jen kvůli „user-mode programs“ [P] https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-ms-dos-device-names |
| S44 | mount do složky od Windows 2000; 26 písmen | ✅, „big server“ ⚠️ → „some machines“ | KB 307889 [P]: „mounted drives are not subject to the 26-drive-letter limit… use mounted drives when you want to gain access to more than 26 drives“ https://mskb.pkisolutions.com/kb/307889 |
| S46 | mount se nezobrazí mezi disky (**v 0.2 vyškrtnuto** — pro Win 10/11 nedoloženo) | — | GetLogicalDrives vrací jen disky s písmenem [P] https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getlogicaldrives ; „This PC“ ve Win 10/11 výslovně nedoloženo — **uživatel ověří na Win 10** |
| S45–46 | programy hlásí volné místo C: (v 0.2 jako mechanismus: program se podívá na začátek cesty) | ✅ pro Win 10/11, „many“ ⚠️ → „some“ | **aktuální doc .NET DriveInfo** [P]: „passing a mounted directory (for example, C:\NetworkMountedDrive) obtains information for the root drive (for example, C:)“ https://learn.microsoft.com/en-us/dotnet/api/system.io.driveinfo.-ctor ; GetDiskFreeSpace bere jen kořen [P]; skutečná chyba Apache Commons IO-209 (2009) https://issues.apache.org/jira/browse/IO-209 |

## Zjištěno navíc, do videa zatím nedáno

- **Zpětné lomítko:** DOS 1.x měl `/` pro přepínače (zvyk z DEC), proto
  DOS 2.0 dal do cest `\`; IBM odmítlo `/` kvůli kompatibilitě s DOS 1.x.
  https://www.os2museum.com/wp/why-does-windows-really-use-backslash-as-path-separator/ ;
  Larry Osterman (MS) https://learn.microsoft.com/archive/blogs/larryosterman/why-is-the-dos-path-character
- Mount do složky: přesun souborů dovnitř se stane kopírováním (MoveFileEx),
  hluboké stromy narazí na MAX_PATH; Koš v době 2000/XP mounty nechápal
  (KB 243514) — pro Win 10/11 neověřeno.
- Na PC-98 byla CD-ROM konvenčně Q:.
