# YouTube — 179 „Why Did Windows File Explorer Keep Freezing?“

Stav: **nahráno 2026-12-03** (`bnQZ13GRmZI`) — metadata, náhled, 13 lokalizací, 15 stop titulků (ASR nebyl), playlist `pocitace`. **Naplánováno na 2026-12-10.** Ručně ve Studiu hotovo (uživatel 2026-12-04): závěrečná obrazovka, americká stopa, termín. Komentář vloží `yt-komentare.timer` (21:15) po zveřejnění; připnout ručně. Draft 4 schválen 2026-12-03, `script 0.4.md` = `script.md`,
72 scén, 10:04. Master hotový, náhled C1, playlist `pocitace` (potvrdil uživatel).

| | |
|---|---|
| ID videa | `bnQZ13GRmZI` |
| master | `render/final-en-179.mp4` (herní PC 500 s, 604,4 s, 1920×1080, −14,0 LUFS, dekódování čisté; S21 zkontrolována na snímku) |
| náhled | `render/thumbnail.jpg` — C1 `FILE EXPLORER` / `WAITING FOR WHAT?`, zbělené okno *(Not Responding)*; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex na všech 12 nových) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S67–S68 (od 9:44), prvky **nahoru** |
| karty | žádné (scénář na jiné video neodkazuje) |
| playlist | **`pocitace`** (*Inside Your Computer*), na konec — potvrdil uživatel, zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S68, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/179-why-did-file-explorer-keep-freezing
python tools/odkaz_web.py --repo --jen 179                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=bnQZ13GRmZI --bez-titulku   # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 179                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-179-why-did-file-explorer-keep-freezing'
```

---

## 1. Titul

```
Why Did Windows File Explorer Keep Freezing?
```

> Titul doplněn o „Windows“ (uživatel 2026-12-10, před zveřejněním); slug zůstal. Wh-otázka, 44 znaků. Odpověď (UI vlákno) v titulu není.

---

## 2. Popis

```
In November 2026, Microsoft announced that File Explorer in Windows 11 had become substantially faster. It had finally found out why the program kept freezing, and the fix was surprising: work that might need the network or the disk was moved off the thread that runs the user interface. That is one of the first rules programmers learn.

This video explains what the UI thread is, why a window says "Not Responding" while the processor sits almost idle, why moving slow work to another thread is only the easy part, what Microsoft's Ian LeGrow said at Ignite about how that work got there in the first place, and where integrating with a cloud service turns into depending on it.

Sources: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-did-file-explorer-keep-freezing/

CHAPTERS
00:00 Microsoft's good news
00:59 One thread for the interface
01:38 Not Responding
02:49 Why not just use another thread?
03:38 "Is that OneDrive file available?"
04:22 Loading, loading, loading
04:56 80% of the hangs
05:42 How did it get there?
07:03 Looking faster vs. being fixed
07:49 Integration or dependency
08:41 A rule, not a feature
09:40 The hundredth feature
```

> **Blok se kopíruje CELÝ.** Archivní snímky video nemá (70 scén `svg`, 2 `sdxl`), takže
> IMAGE CREDITS ani `CREDITS.md` nejsou.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 179` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S13, S21, S27, S32, S36, S41, S50, S54, S60, S67 (`work/timing.json`,
> zaokrouhleno dolů), je jich 12, první na 00:00, nejkratší 34 s (S32 → S36).
> Zdroje podle `factcheck.md` [1]–[16]: primární (přepis BRK396, Microsoft Learn, Android, KB)
> a Windows Latest (jediný zdroj S33 a 20 % rychlejšího otevírání). KB5055627 a Windows Latest 2025
> (zamítnutý „Home page“) ve scénáři nejsou, nejsou ani tady.
> Britský pravopis jako hlas.

---

## 3. Náhled

**Vybráno C1** (2026-12-03): `render/thumbnail.jpg`, zbělené okno správce souborů s *(Not Responding)*,
`FILE EXPLORER` / `WAITING FOR WHAT?`. Původ, otisky: `thumbnail/PUVOD.md`, koncepty v `thumbnail/PROMPT.md`.
`thumb_check`: jas 124/173, saturace 53/173, kontrast 173/173 (nejvyšší na kanálu); ve 150 px čitelné oba nápisy i okno.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex proběhl na všech 12 nových jazycích a nálezy jsou zapracované (`notes.md`, „Překlady“).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 70 z 72 scén je kreslených kódem. S44 a S49 jsou SDXL s malířskou kotvou stylu (kanceláře po setmění), ne fotorealismus a ne skutečné místo. Žádný archiv. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:44** (stopáž 604,3 s; S67 začíná 9:40, S68 je otázka do komentářů). `zaver_check` hlásí S67
i S68 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **156 *Why Can't One Program Take
Over Your Computer?*** (týž playlist, plánování vláken a procesů), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
File Explorer, Windows 11, File Explorer freezing, File Explorer not responding, Not Responding,
UI thread, OneDrive, right-click menu loading, Microsoft Ignite 2026, Ian LeGrow,
background thread, asynchronous programming, responsive UI, technical debt, software engineering,
Windows explained, there's more to it
```

---

## 7. Playlist

**`pocitace`** (*Inside Your Computer — Why It Behaves the Way It Does*, popis začíná
„Why your computer ignores you when it's busy“), na konec. Jsou v něm 156 a 157. Alternativa
`legacy` (162, 173), ale Explorer není „old system still running everything“.
Potvrdil uživatel 2026-12-03, zapsáno v `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S68)

Je v `pripnute-komentare.md`:

```
Which program on your computer still freezes when it shouldn't, and what do you think it's waiting for?
```
