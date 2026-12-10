# YouTube — 183 „Why Does Windows Still Call Your Hard Drive C:?“

Stav: **nahráno 2026-12-05** (https://youtu.be/I4yRDM-krRo, soukromé): nastavení, náhled, 13 lokalizací, 15 titulkových stop, playlist `legacy`. Ručně naklikané (závěrečná obrazovka, americká stopa) a **naplánované na 2026-12-13**. Po zveřejnění zbývá `komentare.py --jen 183` a úklid draftů a kopie na 207. `script 0.6.md` = `script.md`, 54 scén, 9:14
(`work/timing.json`, total 554,9 s). Překlady 13 jazyků po Codexu hotové, 14 SRT vygenerovaných.
**Master hotový** (`render/final-en-183.mp4`, 9:15, dekódování bez chyb), náhled **C1** (`render/thumbnail.jpg`).

| | |
|---|---|
| ID videa | **I4yRDM-krRo** |
| master | `render/final-en-183.mp4` — hotový 2026-12-05 (207), 554,9 s, `ffmpeg -f null` čisté |
| náhled | `render/thumbnail.jpg` — koncept **C1** (vybral uživatel 2026-12-05) |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex na všech 13 přeložených) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S50–S51 (od 8:54), `zaver_check` OK |
| karty | žádné — scénář na jiné video neodkazuje |
| playlist | **`legacy`** (vybral uživatel 2026-12-05), v `playlisty.json` za 182 |
| komentář kanálu | otázka ze S51, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/183-why-is-your-hard-drive-still-called-c
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100 (bez náhledu projde)
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50  (napřed dopsat do playlisty.json)
python tools/komentare.py --jen 183                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-183-why-is-your-hard-drive-still-called-c'
```

---

## 1. Titul

```
Why Does Windows Still Call Your Hard Drive C:?
```

> Titul z `project.json` (wh-otázka, 47 znaků; změněn po prvním draftu z „Why Is Your Hard Drive
> Still Called C:?“). Odpověď (C: je převlek kvůli softwaru, ne kvůli disketám) v titulu není.

---

## 2. Popis

```
Open This PC on almost any Windows computer and the list of drives starts at C. There is no A and no B, on a brand new laptop as much as on a server. The short answer is floppy disks: the first IBM PC had no hard disk at all, its floppy drives were A and B, and when the PC XT added a hard disk in 1983, it got the next free letter.

But that only explains 1983. Floppy drives started disappearing from new PCs back in 2003, so why didn't the list move up? The video goes back to CP/M in 1974, where the letters came from, and to QDOS, the "Quick and Dirty Operating System" that became MS-DOS and was built to be compatible from day one. It compares that with Unix, which never had drive letters, and with NEC's PC-98 computers in Japan, where the hard disk was often A. Then it looks at the programs that wrote C: straight into their code, what broke when Windows ended up on D or E, why the installer has kept Windows on C since Vista, and what C: actually is inside Windows NT: not the disk at all, just a name that points to it.

Sources: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-is-your-hard-drive-still-called-c/

CHAPTERS
00:00 Where did A and B go?
01:46 Back to 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: no letters at all
03:46 In Japan, the hard disk was A
04:47 C: written into the code
05:39 When Windows wasn't on C
06:19 A and B today
06:43 Inside Windows NT
07:42 Disks inside folders
08:18 So why is it still C?

IMAGE CREDITS
Archive photos via Wikimedia Commons: IBM 5150 PC (public domain), IBM PC XT 5160 and PC-9801 computer set (CC0).
```

> **Blok se kopíruje CELÝ.** Povinná atribuce tu žádná není: S03 IBM 5150 je volné dílo, S05 XT
> (phreakindee) a S23 PC-9801 (Darklanlan) jsou CC0 — uvedené zdvořile, bez autora.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 183` (za odstavec o titulcích),
> ručně se nepíše.
>
> Kapitoly ze scén S01, S10, S14, S19, S22, S26, S32, S36, S38, S44, S47 (`work/timing.json`,
> zaokrouhleno dolů), je jich 11, první na 00:00, nejkratší 24 s (S36 → S38), poslední 57 s
> do konce. Hranice S10, S19, S22, S36, S38, S44, S47 sedí na blokových pauzách storyboardu
> (2,4–3,0 s); S14, S26 a S32 dělí dlouhé bloky na větách, které začínají nové téma.
>
> **Co popis záměrně NETVRDÍ** (podle `factcheck.md`): že Vista dá Windows C: vždycky (jen při
> instalaci z média — popis říká „the installer“), že PC-98 mělo disk A: pokaždé („often“; u Windows
> na 2. oddílu B:), ani odkud CP/M písmena vzalo (nedoloženo). „This PC“ je americká i britská
> podoba názvu ve Windows 10/11. Britský pravopis jako hlas.

---

## 3. Náhled

**C1 — vybral uživatel 2026-12-05.** WINDOWS / WHY START AT C:? nad řadou dlaždic disků: A: a B: prázdné
čárkované, C: plná s ikonou pevného disku. Kresba kódem, `thumbnail/gen.py` → `thumbnail/thumb-c1-rada.svg`
→ `render/thumbnail.jpg`. thumb_check: jas 58,0, kontrast 69,6, saturace 24,6 (pásmo 178 náhledů).
Zamítnuté C2 (pevný disk s nálepkou C:) a C3 (disketa A: / WHERE DID IT GO?).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex proběhl na všech 13 přeložených jazycích (cs/de/es podruhé po změnách S05a, S08, S51) a nálezy
jsou zapracované (`notes.md`, „Překlady 13 jazyků“).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 48 z 54 scén je kreslených kódem. Tři archivní snímky (IBM PC 5150, PC XT, PC-9801) jsou upravené jen barevně. S13, S27 a S49 jsou SDXL s malířskou kotvou stylu (obecná kancelář konce 70. let, domácí pracovna 80. let, starý počítač v dnešním pokoji), ne fotorealismus a ne konkrétní skutečné místo. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:54** (stopáž 554,9 s; S50 začíná 8:52, S51 je otázka do komentářů). `zaver_check` hlásí
S50–S51 OK. Dlaždice: **173** (Why did DOS win…) nebo **182** (diskety v jaderném arzenálu), případně
„nejlepší pro diváka“.

---

## 6. Tagy

```
drive letters, C drive, why is the hard drive C, Windows, floppy disk, A drive, B drive,
MS-DOS, CP/M, Gary Kildall, QDOS, Tim Paterson, IBM PC, IBM PC XT, NEC PC-98, Unix,
Windows NT, symbolic link, mount point, backwards compatibility, legacy systems,
computer history, there's more to it
```

---

## 7. Playlist

**`legacy`** — vybral uživatel 2026-12-05 (řada „staré a pořád to jede“, je tam 173 DOS a 182 diskety).
V `playlisty.json` zapsané za 182.

---

## 8. Komentář kanálu (otázka ze S51)

Je v `pripnute-komentare.md`:

```
Do any of your drives use A: or B:? And have you ever had Windows installed on a drive other than C:?
```
