# YouTube — 208 „How Did One Flight Plan Cripple Britain's Airspace?“

Stav: **nahráno 2026-12-18, vychází 2026-12-19 ve 3:00** (popis, náhled, 13 lokalizací, 15 titulkových stop).
`script.md`, 70 scén, 476,4 s (7:56).

| | |
|---|---|
| ID videa | `UUwDVGF1Vbk` |
| master | `render/final-en-208.mp4` |
| náhled | `render/thumbnail.jpg` (T1), původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S68–S69 (od 7:36), prvky **nahoru** (`zaver_check` OK, dole titulek) |
| karty | žádné |
| playlist | **`letectvi`**, zařazeno 2026-12-18 |
| komentář kanálu | otázka ze S69, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/208-how-did-one-flight-plan-cripple-britains-airspace
python tools/nahraj.py $V --k-videu=UUwDVGF1Vbk --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 208                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-208-how-did-one-flight-plan-cripple-britains-airspace'
```

---

## 1. Titul

```
How Did One Flight Plan Cripple Britain's Airspace?
```

> Wh-otázka, 51 znaků, z `project.json`, otázka ze S07. Odpověď (dvě místa se stejným kódem a záloha
> se stejným programem) titul neprozradí.

---

## 2. Popis

```
On 28 August 2023, a public holiday in England, one ordinary flight plan from Los Angeles to Paris reached the computers that process flight plans for British airspace. Less than twenty seconds later, the main system had stopped. So had its backup. An estimated 700,000 passengers were caught up in what followed.

There was nothing wrong with the plan, and it wasn't a cyberattack. This video follows it step by step: two places on the map that share the code DVL, a route that seemed to leave Britain hours before it got there, and software that did something sensible and refused to believe it. Then the other half of the story: why the backup made exactly the same decision, why restarting didn't help, and why twenty seconds of trouble took almost six hours to fix.

A note on the numbers: the NATS report puts the two DVLs around 4,000 nautical miles apart. Measured between the two points, it comes out at about 3,600, so the video says "more than three and a half thousand". The limit of thirty flights an hour did not apply to planes already in the air.

Sources: NATS, Major Incident Investigation Final Report (with the July 2024 addendum); UK Civil Aviation Authority, Independent Review Final Report (CAP 2993).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-did-one-flight-plan-cripple-britains-airspace/

CHAPTERS
00:00 Twenty seconds on a public holiday
00:43 Two places called DVL
01:28 Cutting out the British part
02:29 Why it stopped instead of guessing
03:18 Then the backup took over
03:54 Was there a gap in the software?
04:40 Six things at once
05:09 Why did it take six hours?
05:29 They restarted it
06:00 Sixty plans an hour, by hand
06:19 The call that helped
06:56 What the review said
07:20 Two ways a machine can let you down

IMAGE CREDITS
Devils Lake Regional Airport Knoke Field, Devils Lake, North Dakota — Richard N Horne, CC BY-SA 4.0
2023 Deauville 03 — Remi Mathis, CC BY-SA 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** Archivní snímky jsou dva, S10 a S11, oba CC BY-SA 4.0 (`sources.json`).
> Mapy Natural Earth (volné dílo).
>
> Kapitoly ze scén S01, S08, S15, S24, S31, S37, S43, S47, S50, S54, S56, S62, S65
> (`work/timing.json`, zaokrouhleno dolů). 13 kapitol, nejkratší 19 s.
>
> Popis drží výhrady scénáře: 700 000 je odhad (CAA), výrobce systému se nejmenuje, 4 000 NM je údaj
> zprávy NATS a 3 600 náš výpočet (`factcheck.md`, S11), limit 30 letů se netýkal letadel ve vzduchu (CAA 2.18).

---

## 3. Náhled

Varianta **T, mimo pokus**, koncept T1 (`GROUNDED` / `BY ONE PAGE?`). Původ a měření v `thumbnail/PUVOD.md`,
zadání v `notes.md`, „Náhled — koncepty T“.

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
| **byla použita AI** | **ne.** 68 ze 70 scén je kresleno kódem (33 animací), 2 archivní snímky (S10, S11) upravené jen barevně, žádná scéna SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **7:36** (stopáž 476,4 s; S68 začíná 7:35, S69 s otázkou do komentářů 7:45).
Dole je titulek, prvky **nahoru**. Dlaždice: 209, když už bude venku, jinak 153.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
how did one flight plan cripple britain's airspace, NATS outage 2023, air traffic control failure,
UK airspace closure, flight plan, August 2023 flight delays, duplicate waypoint, DVL waypoint,
Devils Lake, Deauville, fail safe, software bug, backup system failure, redundancy,
air traffic control explained, aviation explained, software failure, there's more to it
```

---

## 7. Playlist

**`letectvi`** (Flight — Why Planes Work the Way They Do), kde jsou 153 i 204. Potvrdil uživatel, zařazeno 2026-12-18.

---

## 8. Komentář kanálu (otázka ze S69)

Vloží `komentare.py` až po zveřejnění (zdroj `pripnute-komentare.md`); připnout ručně:

```
When a system meets something it doesn't understand, should it stop, or set it aside and carry on?
```
