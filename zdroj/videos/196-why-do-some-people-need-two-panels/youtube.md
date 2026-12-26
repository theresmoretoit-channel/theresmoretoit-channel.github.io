# YouTube — 196 „Why Do Some People Need Two Panels?“

Stav: **předělané 2026-12-26, připraveno k novému nahrání** (karta autora, nový hlas v S27, S36, S39, S53, S61). Překlady zkontrolovali čtyři nezávislí agenti.
Master `render/final-en-196.mp4` (.207, 2026-12-26). Verze z 2026-12-13 bez karty se nenahrává.
`script.md` (= `script 0.7.md`), 86 scén, 667.5 s (11:07) včetně osmisekundové karty.

| | |
|---|---|
| ID videa | `NoH1IyVUOP0` (nahráno 2026-12-26; dřívější `tjH_bLNv1YA` a `dXADPsnBfyE` jsou smazané) |
| master | `render/final-en-196.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (CRT se dvěma panely, `TWO PANELS / BETTER, OR HABIT?`), vybral uživatel 2026-12-12; obrazovku s obsahem S01 překreslil nástroj (`thumbnail/t1-s01.png`), původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — kontrola hotová |
| americká stopa | `render/audio-en-US.m4a` (z hlasu s opravami, 2026-12-26), ručně ve Studiu |
| závěrečná obrazovka | S83–S85 (od 10:36), prvky **nahoru** (horní třetina volná) |
| karty | žádné (scénář neodkazuje na jiné video; DOS Shell z 062 vědomě vynechán) |
| playlist | **`pocitace`** (rozhodl uživatel 2026-12-07), doplnit do `playlisty.json` |
| komentář kanálu | osobní text a otázka ze S85, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace (`diagrams/gen/animace.py`, 15 scén).

```bash
V=videos/196-why-do-some-people-need-two-panels
python tools/odkaz_web.py --repo --jen 196                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 196                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-196-why-do-some-people-need-two-panels'
```

---

## 1. Titul

```
Why Do Some People Need Two Panels?
```

> Wh-otázka, 35 znaků. Nevyzrazuje odpověď (první setkání × tisící použití, S76–S82) ani to,
> že spor nemá vítěze.

---

## 2. Popis

```
Press F5, and a file is copied. Press F8, and it's deleted. A computer magazine described exactly that in 1986, and it's still true in two-panel file managers that got updates in 2026. Most people have never used one. For a lot of others, one folder at a time is simply the wrong way to work. So why has this layout refused to die? And is it actually better, or does it only feel better to the people who learned it?

This video follows the idea from Norton Commander on a text screen with no windows, east to Volkov Commander, DOS Navigator and FAR Manager, to Servant Salamander in Prague and Total Commander in Switzerland, and on to Midnight Commander on Linux. Then the argument: GNOME taking the second panel out of its file manager in 2012, a request to Microsoft's PowerToys in 2026, and the one small study that tried to measure which way of working is faster.

The idea for this video came when I noticed that some of my colleagues use Dolphin and others use Krusader. I took part in plenty of flame wars over two-panel file managers myself, and I never understood how anyone could work with just one window. This time I'm trying to understand the Explorer users too.

Sources: review of Norton Commander, COMPUTE! issue 79 (December 1986); N. Bezroukov, OFM Bulletin, Softpanorama (1998); Habr reader poll on two-panel file managers (2011); Open Salamander README and Altap Salamander changelog; C. Ghisler, history of the name Total Commander (ghisler.com); M. de Icaza, tirania.org (2009); GNOME Bugzilla 676858, 696880 and 782339; Linux Mint blog (2012); Microsoft PowerToys issue 45615 (2026); Hacker News discussion of Midnight Commander (2025); student study comparing file managers, University of Regensburg.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-do-some-people-need-two-panels/

CHAPTERS
00:00 F5 copies, F8 deletes
01:21 A screen with no windows
01:52 Norton Commander
02:53 The idea went east
03:35 FAR Manager
04:10 A poll of five thousand people
04:47 Servant Salamander
05:26 Total Commander
05:40 Windows 95 and Explorer
06:09 Midnight Commander
06:30 GNOME removes the second panel
07:30 Fourteen years later, Microsoft
08:18 Both sides are sure they're right
08:41 Has anyone measured it?
09:24 So two panels lose?
09:47 The first time and the thousandth
10:36 Why the layout survived

IMAGE CREDITS
Double Commander running on Linux — xdever, CC BY-SA 3.0
Dos with Norton Commander — Yuri Samoilov, CC BY 2.0
Volkov Commander — Vsevolod V. Volkov, CC BY-SA 3.0
DOS Navigator — ZWitCh, CC BY-SA 4.0
FAR manager — MaxSem, BSD licence
Miguel De Icaza — Jesús Corrius, CC BY 2.0
Midnight Commander 4.7.0.9 on Ubuntu 11.04 — Miguel de Icaza (software), Rprpr, GPL
GNOME2.30 — GNOME, CC BY-SA 3.0
Nemo 4.0.6 screenshot — Linux Mint team (software), VulcanSphere, GPL
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/2.0, creativecommons.org/licenses/by-sa/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Snímky podle `sources.json`/`CREDITS.md`: S04 (Double Commander),
> S17 a S20 (týž snímek NC), S26, S28, S30 (BSD), S47, S48 (GPL), S51, S56 (GPL). S13 (MS-DOS 5)
> je public domain. Snímky Salamandera, Total Commanderu a Windows 95 (S37, S41, S44) pořídil
> uživatel sám, atribuci nepotřebují (`art/PUVOD.md`).
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 196`, ručně se nepíše.
>
> Kapitoly ze scén S01, S12, S16, S23, S30, S33, S37, S41, S43, S47, S49, S59, S63, S66, S72,
> S76, S83 (`work/timing.json`, začátky scén + 8 s karty, zaokrouhleno dolů). 17 kapitol, první na 00:00,
> nejkratší 13 s (S41 → S43), poslední 32 s do konce.
>
> **Popis neprozrazuje odpověď**: pokládá otázku „lepší, nebo zvyk“ a jmenuje studii, ale ne
> její výsledek ani výklad S76–S82. Zdroje podle `factcheck.md` (primární; Wikipedie ne).
> Britský pravopis jako hlas.

---

## 3. Náhled

**Varianta T** (tmavá šablona; pokus S/T neběží, všechna videa dál T — `docs/thumbnail-styl.md`).
Zapsat do `thumbnail/PUVOD.md` řádkem `Varianta pokusu: T (mimo pokus…)`. Dva koncepty, vybírá
uživatel:

**T1 — obrazovka.** Nadpis `TWO PANELS`, otázka `BETTER, OR HABIT?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: an old beige CRT computer
monitor seen slightly from the side, its screen glowing bright blue with
two side-by-side panels of a text-mode file manager (two tall blue
rectangles with light cyan double borders and rows of tiny unreadable
cyan text, one row in each panel highlighted). Sharp, bright, filling
roughly the middle third of the frame. Nothing else in the shot — no
keyboard, no desk, no hands, no logos, no readable words on the screen.

Top of frame: the words TWO PANELS in bold white distressed grunge
capitals, very large, spanning about 80% of the width.

Bottom of frame: the question BETTER, OR HABIT? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright blue screen against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — klávesa.** Nadpis `F5`, otázka `SINCE 1986. WHY?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone). In the
centre, one single subject: a single worn beige keyboard key with the
label F5, close up and slightly from above, its top shiny and polished
from decades of pressing, caught in a sharp white spotlight. Filling
roughly the middle third of the frame. Nothing else in the shot — no
other keys, no keyboard, no hands, no logos.

Top of frame: the word F5 in bold white distressed grunge capitals,
very large.

Bottom of frame: the question SINCE 1986. WHY? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright key against the dark ground. Clean, uncluttered,
readable when scaled down to 150 pixels wide.
```

> Hlídat: u T1 musí ve 150 px být poznat **dva modré panely vedle sebe** (to je celé téma);
> nástroj nesmí na obrazovku napsat čitelný text ani jméno programu (Norton je ochranná známka).
> U T2 musí být na klávese F5 a nic jiného čitelného; dvojí „F5“ (nadpis i klávesa) je záměr,
> ale kdyby působilo jako duplikát, nadpis zkrátit na otázku. Ani jeden koncept neprozrazuje
> odpověď (zvyk × nástroj). Po dodání: `-strip`, 1280×720, `thumb_check.py`,
> `thumbnail/PUVOD.md`, pak `thumbnails.set` (50).

### A/B test ve Studiu (připraveno 2026-12-24, zakládá uživatel ručně)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | Why Do Some People Need Two Panels? | `render/thumbnail.jpg` |
| B | Why Has F5 Copied Files for Forty Years? | `render/thumbnail-b.jpg` (`F5` / `STILL COPYING?`) |

Titul B: opora S01–S03, S20, S84; návrh agenta. Stav: **založený uživatelem 2026-12-26 u nového videa**; dokud běží, na titul ani náhled přes API nesahat. Než se přes API sáhne na titul, popis, lokalizace nebo náhled,
přečti si `docs/thumbnail-styl.md`, „A/B test ve Studiu: jak ho založit“.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** Většina scén je kreslená kódem (15 animací); 1 SDXL scéna (S12) je malovaná ilustrace podle kotvy stylu. Archivní snímky obrazovek programů z Wikimedia Commons upravené jen barevně a vsazené do rámu; tři snímky obrazovek pořídil uživatel. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:47** (stopáž 667.5 s; S83 začíná 10:36, S85 s otázkou do komentářů 10:54). Obsah
S83–S85 je jen pod `ZAVER_Y` (`pod_zaverem`), horní třetina volná — prvky **nahoru**.
Dlaždice: **062 Why Doesn't Windows Have Proper Tools?** (Windows Commander, DOS Shell —
přímé pokračování), nebo „nejlepší pro diváka“.

---

## 6. Tagy

```
two-panel file manager, orthodox file manager, dual pane file manager, Norton Commander,
Total Commander, FAR Manager, Midnight Commander, Volkov Commander, DOS Navigator,
Servant Salamander, Altap Salamander, Double Commander, Windows Explorer, File Explorer,
Nautilus, GNOME, Linux Mint Nemo, PowerToys, DOS, computer history, F5 copy F8 delete,
there's more to it
```

---

## 7. Playlist

**`pocitace`** (*Inside Your Computer — Why It Behaves the Way It Does*), na konec; rozhodl
uživatel 2026-12-07. Slug doplnit do `playlisty.json`.

---

## 8. Komentář kanálu (osobní text a otázka ze S85)

Celé znění je v `pripnute-komentare.md` (schválil uživatel 2026-12-25), vloží `komentare.py` až po zveřejnění; připnout ručně.
