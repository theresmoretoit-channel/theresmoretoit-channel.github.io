# YouTube — 217 „How Did You Debug a Program Made of Cardboard?“

Stav: podklady hotové 2026-12-23, **nahráno** (`Iq4w2xD3scA`), vychází 2026-12-29 21:00. `script.md` 0.5, 571,7 s (9:32).

| | |
|---|---|
| master | `render/final-en-217.mp4` (571,7 s, −14,0 LUFS) |
| náhled | `render/thumbnail.jpg` (T1) |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S72–S73 (od 9:07), prvky **nahoru** (diagramy kreslí jen dole) |
| karta | S44 v 5:41 → 212 (cookies a zombíci, záplaty Mark I) |
| playlist | **`legacy`** |
| komentář kanálu | otázka ze S73, viz bod 8 |

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj `en-US`.

---

## 1. Titul

```
How Did You Debug a Program Made of Cardboard?
```

---

## 2. Popis

```
Around 1973, someone at IBM wrote a first computer program. The computer rejected it. One comma was missing, and fixing it meant a new sheet of paper, a new piece of cardboard and another wait.

We follow that one program through a world where a line of code was a card, a bug could cost you most of a day, and a dropped box was a disaster. On the way: the woman who caught the Apollo programmers' missing brackets, a full stop that turned a loop into nonsense, a kick somebody regretted, and the piece of 1928 that may still be in your terminal.

A few notes on what isn't certain. Dale Fisk's story comes from one memoir, and the tale of the kicked deck reached Fisk second-hand. Fred Webb's story is one person's memory, written down 26 years later. Punched card shops worked in different ways, so your own memories may differ. If they do, we'd love to hear them.

Sources:
Dale Fisk, Programming with Punched Cards (2005): http://www.columbia.edu/cu/computinghistory/fisk.pdf
The Compatible Time-Sharing System: A Programmer's Guide, MIT (1963): https://www.bitsavers.org/pdf/mit/ctss/CTSS_ProgrammersGuide.pdf
IBM, The punched card: https://www.ibm.com/history/punched-card
Astronomy, Elaine Denniston: The woman who corrected Apollo's code: https://www.astronomy.com/space-exploration/elaine-denniston-the-woman-who-corrected-apollos-code/
Fred Webb's memory of the FORTRAN typo, RISKS Digest 9.54 (1989): https://catless.ncl.ac.uk/Risks/9/54
NASA, Mariner 1: https://science.nasa.gov/mission/mariner-1/
Ken Shirriff, IBM, sonic delay lines, and the history of the 80x24 display (2019): https://www.righto.com/2019/11/ibm-sonic-delay-lines-and-history-of.html

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-did-you-debug-a-program-made-of-cardboard/

CHAPTERS
00:00 One missing comma
00:46 How do you debug cardboard?
00:55 One card, one line
01:48 Where on the card you were
02:16 It started with a pencil
02:58 The woman who noticed things
03:35 Change a comma to a full stop
04:03 The typo and the spacecraft
04:39 Now run your program. Well... no
05:35 Where the patch comes from
06:04 Drop the box
06:50 A big kick
07:28 What killed the cardboard?
08:26 The price of a mistake
08:43 The cardboard never quite left
09:19 A question for you

IMAGE CREDITS
PunchCardDecks.agr — ArnoldReinhold, CC BY-SA 2.5
IBM Keypunch Machines in use — born1945, CC BY-SA 2.0
Keypunching at Texas A&M2 — Cushing Memorial Library and Archives, Texas A&M, CC BY 2.0
Harvard Mark I program tape.agr — ArnoldReinhold, CC BY-SA 3.0
Punched card program deck.agr — ArnoldReinhold, CC BY-SA 3.0
via Wikimedia Commons, colour and crop adjusted
Licences: creativecommons.org/licenses/by-sa/2.5, /by-sa/2.0, /by/2.0, /by-sa/3.0
```

> Kapitoly ze scén S01, S09, S10, S14, S17, S23, S29, S33, S35, S43, S46, S53, S59, S66, S68, S73 (`work/timing.json`, dolů).

---

## 3. Náhled

Varianta **T, mimo pokus**. `render/thumbnail.jpg` (T1), původ v `thumbnail/PUVOD.md`.

### A/B test ve Studiu (připraveno 2026-12-24, zakládá uživatel ručně)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | How Did You Debug a Program Made of Cardboard? | `render/thumbnail.jpg` |
| B | What Happened When You Dropped Your Program? | `render/thumbnail-b.jpg` (`YOUR CODE` / `WHAT NOW?`, T2) |

Titul B: opora S47–S58; návrh agenta. Stav: **nastaven uživatelem 2026-12-24, před vydáním**; dokud běží, na titul ani náhled přes API nesahat. Než se přes API sáhne na titul, popis, lokalizace nebo náhled,
přečti si `docs/thumbnail-styl.md`, „A/B test ve Studiu: jak ho založit“.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| pro děti | **ne** |
| **byla použita AI** | **ne.** Scény jsou kreslené kódem, pět archivních fotek je upravených jen barevně a ořezem, žádné SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

---

## 6. Tagy

```
punched cards, punch cards, history of programming, debugging, fortran, computer history, ibm, mainframe, batch processing, keypunch,
elaine denniston, apollo software, mariner 1, 80 columns, terminal, dale fisk, 1970s computing, software patch, old computers, there's more to it
```

---

## 8. Komentář kanálu (otázka ze S73)

```
If every run of your program cost you a day, would you write better code? Or just less of it?
```
