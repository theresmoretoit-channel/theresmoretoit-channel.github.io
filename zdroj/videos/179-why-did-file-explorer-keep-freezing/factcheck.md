# 179 — fact check

Ověřeno 2026-11-30 proti `script 0.1.md` (68 scén).
**Opravy zapracované do `script 0.2.md`** (S18 ponechán: osobní zkušenost, ne opora argumentu). Značky: **[P]** primární
zdroj, **[S]** sekundární, **[V]** vlastní úvaha/výpočet. Čísla v hranatých
závorkách odkazují na seznam zdrojů na konci.

**Souhrn: ❌ 3** (S39 „no measurements were shown“, S50 „Explorer freezing“,
S51 „Home page load more quickly“), **⚠️ 5** (S01 „opens“, S03 obecnost,
S18 doložit dokumentací, S33 „grew and shifted“ je popis Windows Latest,
S35 „dozens of times a day“). Ostatní ✅ nebo jde o názor či úvahu, ne
o tvrzení.

**Hlavní zjištění:** existuje **primární zdroj** — záznam a oficiální přepis
session BRK396 z Ignite [1][2]. Všechny LeGrowovy citace ve scénáři jsou
v přepisu, takže nestojí jen na Windows Latest.

---

## S01–S07 — oznámení

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01 | In November 2026 | [P] BRK396, středa 18. 11. 2026, Ignite 17.–20. 11. 2026, San Francisco [1][2] | ✅ |
| S01 | File Explorer, it said, now **opens** substantially faster | [P] LeGrow: *„it'll display substantially faster than months ago because we've moved all these things off the UI thread onto separate background threads“* [2]. Sloveso **opens** je z titulku Windows Latest [3]; v přepisu je **display**, a v kontextu menu. | ⚠️ |
| S02 | finally found out why it kept freezing, lagging, endless loading indicators | [P] *„we get rid of about 80% of the hang-causing things in Explorer“*, *„some of the menu items would say loading loading loading loading“* [2]; Insider blog 17. 8. 2026: *„We've analyzed the issues behind many of the freezes, hangs, and delays“* [4] | ✅ |
| S03 | Network and disk operations were moved off the UI thread | [P] *„a lot of the things that might require the network or a disk check were moved off on separate threads“* [2]. Scénář to zobecňuje na **všechny** síťové a diskové operace (připomínka uživatele). | ⚠️ |
| S05 | OneDrive check could hold up the thread that draws the window and responds to clicks | [P] *„File Explorer has its UI thread, which keeps things responsive … Oh, is that OneDrive file available or not? I'll do a network check.“* [2]; Win32: zaseknuté UI vlákno *„can neither redraw nor can it accept input from the user“* [5] | ✅ |
| S06 | one of the first rules GUI programmers learn | Hodnocení, ne fakt. Pravidlo samo doložené [5][6]. | ✅ úvaha |
| S07 | one of the largest software companies, one of its most used programs, fixing it in 2026 | obecně známé; rok [P] [2] | ✅ |

**Navržené znění S01** (drží se slovesa z přepisu):
```
File Explorer, it said,
had become substantially faster.
```

**Navržené znění S03:**
```
And the fix?
A lot of the work that might need
the network or the disk
was moved off the thread
that runs the user interface.
```

## S08–S20 — UI vlákno

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S08–S10 | one main UI thread; handles clicks, keyboard, window events, keeps the screen up to date | [P] WinForms: interakce *„such as a key press, a mouse click, or resizing the window“* jde *„to the thread that created and manages the UI“* [7]; Win32: DWM posílá vstup *„into the thread-specific message queue“* [5]. Pozor: UWP/WPF mají zvláštní **render thread** [6]; Explorer je ale Win32 a ten kreslí na UI vlákně [5]. | ✅ |
| S11 | a thread can only do one thing at a time | [P] UWP: *„Only one instruction can execute on that thread at a time.“* [6] | ✅ |
| S12–S13 | while it waits, the window stops reacting | [P] [5] | ✅ |
| S14 | after about five seconds Windows says so in the title bar | [P] *„If a message has not been retrieved within 5 seconds, the DWM declares the window to be hung“*; ghost okno *„adding "Not Responding" to the title bar“* [5]; `IsHungAppWindow`: *„The Windows timeout criteria of 5 seconds is subject to change.“* [8]. Stránka [5] je archivní (Windows 7), [8] aktuální. Detekce i označení sedí, „about“ kryje *„subject to change“*. | ✅ |
| S15 | processor idle, SSD fine, thread busy waiting | [V] přesně tak čekání na síť vypadá; ilustrace, ne měření | ✅ |
| S16–S17 | never make the UI thread wait; slow disk, network, server, calculation → background thread / async | [P] *„Keep the code for UI threads simple; remove as many blocking API calls as possible.“*, *„Queue long-running or blocking operations as background tasks“* [5]; UWP *„Write event handlers to return quickly.“* [6] | ✅ |
| S18 | C++ Builder, Qt, Android — you ran into this rule early | Android doložen [9]. U Qt a C++ Builderu tvrzení odpovídá jejich dokumentaci (GUI třídy jen z hlavního vlákna, `TThread.Synchronize`), **ale ověřeno ze znalosti, ne z dokumentu.** Riziko nízké. | ⚠️ doložit |
| S19 | Android: no response to input for about five seconds → system offers to close the app | [P] *„If your app has not responded to an input event (such as a key press or screen touch) within 5 seconds“*; *„The ANR dialog gives the user the opportunity to force quit the app.“* [9] | ✅ |
| S20 | users don't care; feels broken | názor | ✅ úvaha |

## S21–S26 — proč nestačí další vlákno

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S22 | background thread can't reach into the window; result goes back to UI thread | [P] *„It's unsafe to call a control directly from a thread that didn't create it.“*, *„Use the … Control.Invoke method“* [7]; UWP: *„You can't update the UI from a background thread but you can post a message to it“* [6]; Win32: *„requires a well-thought out messaging mechanism to inform the UI thread when work has been completed“* [5] | ✅ |
| S23 | the answer may arrive when you're already in another folder | [V] obecná vlastnost asynchronního návrhu (zastaralá odpověď); Explorer se netvrdí | ✅ |
| S24–S25 | interface must show something meanwhile; designing for the unknown is the hard part | [V] úvaha; přímo navazuje na *„loading loading loading loading“* [2] | ✅ úvaha |

## S27–S40 — co Explorer dělal a oprava

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S27 | Ian LeGrow, Microsoft's corporate vice president for the core of Windows (v0.3; dřív „for Core OS“, změněno po poslechu, aby divák nečetl Core OS jako jiný systém), answering questions at Ignite | [P] stránka session: oba řečníci *„Executive (CVP+)“* [1]; LeGrow: *„I lead an engineering team that does the core OS of Windows“* [2]; [S] *„Corporate Vice President for Microsoft's Core Operating Systems PM Team“* (úryvek jeho řečnické stránky, dnes 404), Windows Latest *„CVP of Core OS“* [3]. Citace jsou z Q&A části session [2]. | ✅ |
| S28 | „Oh, is that OneDrive file available or not? I'll do a network check.“ | [P] doslova [2] | ✅ |
| S29 | some files may only exist in the cloud; finding out may need the network | [V] soubory OneDrive „jen online“; přesně to říká citace v S28 | ✅ |
| S31 | disk checks and other operations touching storage or network | [P] *„things that might require the network or a disk check“* [2] | ✅ |
| S32 | right-click menu items said „loading, loading, loading, loading“ because they fetched from the network | [P] *„some of the menu items would say loading loading loading loading“* [2]; [S] *„because it was seeking things from the network“* [3] | ✅ |
| S33 | menu grew and shifted under the cursor; people clicked the wrong item | [S] **jen Windows Latest, vlastními slovy autora:** *„caused misclicks, as the menu grew and shifted under your cursor“* [3]. Microsoft: *„the menu became cluttered and sluggish“* [4]. Mechanismus je věrohodný, ale **není to výrok Microsoftu**. | ⚠️ |
| S34 | menu appeared before it knew what was in it | [V] vyplývá z S32 | ✅ |
| S35 | unpleasant „dozens of times a day“ | žádná data o počtu kliknutí | ⚠️ |
| S36 | hygiene sweep, moved onto separate threads | [P] doslova [2] | ✅ |
| S37 | about eighty per cent of the hang-causing things | [P] *„we get rid of about 80% of the hang-causing things in Explorer“* [2] | ✅ |
| S38 | not 80 % faster; 80 % of causes | [P] znění [2]; [S] Windows Latest: *„so some hangs remain“* [3] | ✅ |
| S39 | **no measurements were shown** of how much faster it is | ❌ Ve **stejné session** LeGrow uvedl, že Start, File Explorer, Task Manager, Quick Settings a Settings se otevírají *„about 20% faster on 8GB PCs“* [3]. Číslo tedy zaznělo — jen se týká **otevírání**, ne zasekávání, a není nezávislé. | ❌ |
| S40 | not a new rendering engine or file system; moving work off the UI thread | [P] [2] | ✅ |

**Navržené znění S39:**
```
So some hangs remain.
And so far, nobody outside Microsoft
has measured
how much it actually helps.
```
(Nezávislé měření jsem nenašel; Windows Latest píše, že benchmark Microsoft
nesdílel [3].)

## S41–S53 — jak se to tam dostalo

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S41–S42 | „What happened over time was things got added to the UI thread that shouldn't have been there.“ | [P] doslova [2] | ✅ |
| S43 | nobody sat down and decided… | **interpretace** citace „over time“, ne doložený výrok (připomínka uživatele) | ✅ úvaha |
| S43b | a company with this much money and experience didn't simply forget a rule beginners learn early on; it drifted away from it, one small addition at a time | **interpretace** (přidáno po poslechu, uživatel chtěl zostřit paradox). Opírá se o: pravidlo je mezi prvními, která se učí (S06, S16–S19); Microsoft ho sám píše do dokumentace (S61); LeGrow: věci se do UI vlákna přidávaly postupem času (S42) [2]. „This much money“: Microsoft patří k největším softwarovým firmám světa (S07), obecné, bez čísla | ✅ úvaha |
| S44 | decades of history | [V] Průzkumník je od Windows 95 (1995), tedy 31 let | ✅ |
| S45 | network locations, cloud storage, previews, file details, context menus | obecně známé funkce Exploreru | ✅ |
| S46–S49 | additions looked harmless; shortcuts; chain of calls; nobody wants to touch it | **obecný mechanismus technického dluhu, ne interní historie Exploreru.** Text to nepředstírá (S46 *„probably“*), S48 odpovídá citaci [2]. S49 je čistá úvaha. | ✅ úvaha |
| S50 | **2021, users on Microsoft's own forums described Explorer freezing with OneDrive** | [P] vlákno z **23. 8. 2021**, build 22000.132, tedy **Insider, před vydáním** Windows 11 (5. 10. 2021): *„When I open the file explorer and click on the OneDrive folders, it takes long time to open my folders and sometimes it even freezes.“* [10]. Mrzly **složky OneDrive**, ne Explorer jako celek; a psali to testeři. **v0.4:** zdroj je jeden příspěvek a obraz říká A TESTER REPORTED, takže i hlas jednotné číslo („a tester“). | ❌ přesnost |
| S51 | **in 2025 it made the Home page load more quickly** | Release note KB5055627 (25. 4. 2025) o rychlejším Home **nic neříká** [11]; stojí to jen na tom, co Microsoft řekl Windows Latest [12]. | ❌ slabý zdroj |
| S51 | started testing loading Explorer in the background | [P] Insider blog 21. 11. 2025, build 26220.7271: *„We're exploring preloading File Explorer in the background to help improve File Explorer launch performance.“* [13]. Do stabilní verze se podle všeho nedostal [14]. | ✅ |
| S52 | that doesn't help when you right-click | [S] preloading *„did nothing for the sluggish right-click menu“* [3]; [V] logicky | ✅ |

**Navržené znění S50** (k obavě uživatele: neříká, že Microsoft pět let
ignoroval tentýž problém, jen že lidé podobné příznaky hlásili):
```
And people did notice.
In 2021, before Windows 11 was even out,
testers on Microsoft's own forums
said OneDrive folders in Explorer
took ages to open,
and sometimes froze.
```

**Navržené znění S51** (místo nedoloženého Home dvě věci, které Microsoft
sám dokládá; S52 na obě sedí):
```
Microsoft did try
to make Explorer feel faster.
In 2025, it started testing
loading Explorer in the background,
before you even open it.
And in June 2026,
an update sped up its launch.
```
[P] KB5095093, 23. 6. 2026: *„Improves the speed and performance of File
Explorer launch.“* [15]

## S54–S68 — integrace vs. závislost, závěr

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S54–S59 | integrace vs. závislost; cloud icon | inženýrský princip, ne tvrzení o faktech; stavové ikony OneDrivu v Exploreru existují | ✅ úvaha |
| S61 | Microsoft makes Windows, the dev tools, and documentation telling developers not to block the UI thread | [P] věcně [5][6] (*„remove as many blocking API calls as possible“*, *„Write event handlers to return quickly“*). Doslova *„don't block the UI thread“* tam není — scénář to necituje, parafrázuje. | ✅ |
| S62–S65, S67 | pointa, názor | — | ✅ názor |
| S64 | another assistant, another recommendation panel | odkaz na Copilot a doporučení ve Startu a Exploreru; rétorika | ✅ |
| S66 | Microsoft says it has done much of that; will reach everyone later | [P] 80 % příčin [2]; nové menu jde postupně s KB5127936 (28. 10. 2026) [3][16] | ✅ |

## Výslovnost (pro `pronounce`, ne fakta)

LeGrow (automatický přepis z Ignite ho píše *„Lagro“* [2], tedy
„luh-GROH“), Qt („cute“), C++ Builder, letopočty 2021, 2025, 2026.

---

## Zdroje

1. Microsoft Ignite 2026, session BRK396 *Raising the Bar for Windows Quality: Built with Your Feedback* (Ian LeGrow, Robin Seiler), 18. 11. 2026: https://ignite.microsoft.com/en-US/sessions/1787856633494001EZjH-1791588070182001CQou — záznam https://medius.microsoft.com/Embed/video-nc/afdd94fe-40ff-48d1-9d42-497a5f5cc54e
2. Oficiální přepis BRK396: https://medius.microsoft.com/video/asset/Transcript/afdd94fe-40ff-48d1-9d42-497a5f5cc54e
3. Windows Latest, 29. 11. 2026: https://www.windowslatest.com/2026/11/29/loading-loading-loading-microsoft-reveals-why-windows-11s-file-explorer-kept-hanging-and-says-it-now-opens-substantially-faster/
4. Windows Insider Blog, *Improving File Explorer & Context Menu*, 17. 8. 2026: https://blogs.windows.com/windows-insider/?p=179122
5. Microsoft Learn (archiv, Windows 7), *Preventing Hangs in Windows Applications*: https://learn.microsoft.com/en-us/previous-versions/windows/win32/win7appqual/preventing-hangs-in-windows-applications
6. Microsoft Learn (UWP), *Keep the UI thread responsive*: https://learn.microsoft.com/en-us/windows/uwp/debug-test-perf/keep-the-ui-thread-responsive
7. Microsoft Learn, *How to make thread-safe calls to controls* (WinForms): https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/how-to-make-thread-safe-calls
8. Microsoft Learn, `IsHungAppWindow`: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-ishungappwindow
9. Android Developers, *ANRs*: https://developer.android.com/topic/performance/vitals/anr
10. Microsoft Tech Community, *OneDrive issues on Windows 11*, 23. 8. 2021: https://techcommunity.microsoft.com/discussions/windows11/onedrive-issues-on-windows-11/2674325
11. Microsoft Support, KB5055627, 25. 4. 2025: https://support.microsoft.com/kb/5055627
12. Windows Latest, 30. 4. 2025: https://windowslatest.com/2025/04/30/windows-11-kb5055627-finally-makes-file-explorer-faster-on-windows-11-24h2
13. Windows Insider Blog, build 26220.7271, 21. 11. 2025: https://blogs.windows.com/windows-insider/2025/11/21/announcing-windows-11-insider-preview-build-26100-7271-dev-beta-channels/
14. Windows Latest, 28. 6. 2026: https://www.windowslatest.com/2026/06/28/microsoft-begins-rolling-out-a-faster-file-explorer-on-windows-11-and-no-its-not-preloading/
15. Microsoft Support, KB5095093, 23. 6. 2026: https://support.microsoft.com/help/5095093
16. Windows Latest, 29. 10. 2026: https://www.windowslatest.com/2026/10/29/windows-11s-faster-customizable-right-click-menu-released-enable-it-right-now-using-these-steps/
