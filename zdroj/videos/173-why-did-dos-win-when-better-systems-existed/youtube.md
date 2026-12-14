# YouTube — 173 „Why Did DOS Win When Better Operating Systems Existed?“

Stav: **naplánováno na zveřejnění 15. 12. 2026 21:00** (posunuto 2026-12-14 o den kvůli 204) (přesunuto z 5. 12. uživatelem 2026-12-05, na 5. 12. šlo 189). Ručně ve Studiu hotovo (uživatel 2026-11-28): zbylých 13 titulkových stop, americká stopa, závěrečná obrazovka, 3 karty. Přes API 2026-11-28: nastavení, popis, tagy, náhled, lokalizace 13, titulky jen `en` + `en-US`, playlist `legacy`. **Zbylých 13 titulkových stop nahraje uživatel ručně ve Studiu** (šetří kvótu); automatický přepis nesmazán. Draft schválený (2026-11-27), `script 0.6`.

| | |
|---|---|
| ID videa | `wjjMoaTJ0nk` — https://www.youtube.com/watch?v=wjjMoaTJ0nk (MP4 nahrál uživatel 2026-11-27) |
| master | `render/final-en-173.mp4`, 666,2 s, 1920×1080, 207, dekódování čisté, −14,0 LUFS, 44,8 MB |
| náhled | `render/thumbnail.jpg` — C1 (disketa s cenovkou `$40`, `DOS` / `WHY THIS ONE?`) přes obrázkový nástroj, viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`; překlady 1× Codex |
| americká stopa | `render/audio-en-US.m4a` (`af_heart` 0,9465), ručně ve Studiu |
| závěrečná obrazovka | S87–S89 (od 10:46), **horní polovina** (níž) |
| karty | **3**: 3:11 → 156, 5:25 → 076, 7:36 → 161 (níž) |
| playlist | **`legacy`** (potvrdil uživatel 2026-11-27, zapsáno v `playlisty.json`) |
| komentář kanálu | otázka ze S89 (níž) |
| shorty | zatím nejsou |

**Ručně ve Studiu:** závěrečná obrazovka, tři karty, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly a časy karet tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/173-why-did-dos-win-when-better-systems-existed
python tools/nahraj.py $V --k-videu=wjjMoaTJ0nk --bez-titulku                 # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V --id wjjMoaTJ0nk                 #  50  (--id, dokud není v analytics)
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 173                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-173-why-did-dos-win-when-better-systems-existed'
```

---

## 1. Titul

```
Why Did DOS Win When Better Operating Systems Existed?
```

---

## 2. Popis

```
In 1982, buyers of the IBM PC could choose their operating system. One cost forty dollars, the other two hundred and forty. Almost everyone took the cheap one, and under the name MS-DOS it went on to run most of the world's PCs for over a decade. Yet it could run only one program at a time, and better systems already existed for the same machine, including one from Microsoft itself.

This video follows how a quick-and-dirty system from a small Seattle company became the standard: Gary Kildall and CP/M, Concurrent DOS and Xenix, Compaq and the clone makers, and Lotus 1-2-3 as the test every PC had to pass. And then a rival DOS arrived that was better and ran the same programs. So why did it lose?

Sources: Caldera, Inc. v. Microsoft Corp., 72 F. Supp. 2d 1295 (D. Utah 1999), memorandum opinion; US Department of Justice, Complaint and Competitive Impact Statement, United States v. Microsoft, Civ. No. 94-1564 (1994); A. Schulman, "Examining the Windows AARD Detection Code", Dr. Dobb's Journal, September 1993; Computer History Museum, "Fifty Years of the Personal Computer Operating System".

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-did-dos-win-when-better-systems-existed/

CHAPTERS
00:00 Forty dollars or two hundred and forty
01:18 Gary Kildall and CP/M
02:22 Microsoft's own Unix
03:03 Why DOS was so simple
03:45 Where DOS came from
05:08 The clone makers
05:33 Lotus 1-2-3 and the toughest test
06:14 The loop closes
07:09 A DOS that ran the same programs
07:59 Three walls
08:48 Error 2726
09:21 The emails and the lawsuit
10:09 So why did DOS win?

IMAGE CREDITS
IBM PC 5150 — Ruben de Rijcke, CC BY-SA 3.0
Compaq Portable — Rama & Musée Bolo, CC BY-SA 2.0 FR
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by-sa/2.0/fr
```

> **Blok se kopíruje CELÝ.** Povinná atribuce u S31 a S44 (oba archivní snímky, oba `CC BY-SA`
> podle `sources.json`). Jiné archivní snímky video nemá, proto chybí věta o public domain.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 173` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> **Pointa se neprozrazuje:** popis neříká nic o licencích za procesor, AARD kódu ani o tom, že
> rozhodly smlouvy a Windows (S69–S86). Kapitola „Error 2726“ je zvědavá, ne vysvětlující.
>
> Kapitoly ze scén S01, S12, S19, S25, S31, S43, S46, S52, S60, S68, S72, S77, S82
> (`work/timing.json`, zaokrouhleno dolů), je jich 13, první na 00:00, nejkratší 25 s (S43 → S46).
> Zdroje z `factcheck.md`.

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept C1 (disketa s cenovkou), dodal uživatel 2026-11-27. Původ
a kontrola textu v `thumbnail/PUVOD.md`; prompty C1–C3 v `thumbnail/PROMPT.md`.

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
| **byla použita AI** | **ne**. 86 z 90 scén je kreslených kódem, 2 jsou archivní snímky upravené jen barevně (IBM PC 5150, Compaq Portable). S60 a S77 jsou malované ilustrace ze SDXL (obecná kancelář z roku 1988, obecná soudní síň se spisy), ne skutečné místo ani událost. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:46** (S87 začíná 10:40, video končí 11:06). `zaver_check` hlásí S87–S89 OK, spodní rohy
jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh **076 *How Did Windows
Win Without Inventing the GUI?*** — navazuje na závěr („the deals, and Windows“).

### Karty

| čas | scéna | video |
|---|---|---|
| 3:11 | S26 (čip neumí oddělit programy) | 156 *Why Can't One Program Take Over Your Computer?* |
| 5:25 | S45 (Microsoft prodává DOS všem výrobcům) | 076 *How Did Windows Win Without Inventing the GUI?* |
| 7:36 | S65 (640 kilobajtů) | 161 *How Hard Was It to Make a DOS Game?* |

---

## 6. Tagy

```
why did dos win, ms-dos, pc dos, dr-dos, digital research, gary kildall, cp/m, microsoft history,
ibm pc, qdos, tim paterson, xenix, concurrent dos, compaq, ibm compatible, lotus 1-2-3,
network effect, windows 3.1, aard code, caldera v microsoft, computer history, there's more to it
```

---

## 7. Playlist

**`legacy`** (*Legacy Tech — The Old Systems Still Running Everything*), potvrdil uživatel
2026-11-27; v `playlisty.json` poslední. Zařadí `playlisty.py` po zveřejnění.

---

## 8. Komentář kanálu (otázka ze S89)

```
Think of the software you use every day. Do you use it because it's the best, or because everyone else does?
```
