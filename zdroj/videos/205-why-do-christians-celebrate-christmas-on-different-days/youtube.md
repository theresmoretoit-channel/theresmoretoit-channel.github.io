# YouTube — 205 „Why Do Christians Celebrate Christmas on Different Days?“

Stav: **nahráno 2026-12-15, naplánováno na 2026-12-16 16:00** (`ygYk9ZKtuyI`): MP4 ručně, přes API metadata, náhled, lokalizace 13 jazyků,
15 titulkových stop, oba playlisty. Draft a kopie na .207 smazány. **Zbývá:** ve Studiu americká stopa,
a závěrečná obrazovka; po zveřejnění komentář kanálu (`komentare.py --jen 205`). Podklady webu odeslány, stránka přibude sama.
`script.md` (= `script 0.4.md`), 69 scén, 500,9 s (8:21).

| | |
|---|---|
| ID videa | `ygYk9ZKtuyI` |
| master | `render/final-en-205.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (trhací kalendář se 7. lednem), původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S67–S69 (od 7:59), prvky **nahoru** (`zaver_check` OK, dole titulek) |
| playlist | **`legacy`** + **`spolecnost`**, vloženo 2026-12-15 |
| komentář kanálu | otázka ze S69, viz bod 7 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

```bash
V=videos/205-why-do-christians-celebrate-christmas-on-different-days
python tools/nahraj.py $V --k-videu=ygYk9ZKtuyI --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 205                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-205-why-do-christians-celebrate-christmas-on-different-days'
```

---

## 1. Titul

```
Why Do Christians Celebrate Christmas on Different Days?
```

---

## 2. Popis

```
In Moscow, Christmas falls on 7 January. In Athens, it's on 25 December. Both cities are Orthodox, and neither has the wrong day: they just count with different calendars. So why do the biggest Orthodox churches still follow one that the rest of us dropped centuries ago?

This video follows the old calendar from Julius Caesar to today. Its year is about eleven minutes too long, and over the centuries that pulled Easter away from the start of spring. In 1582, Pope Gregory XIII deleted ten days, and Protestant and Orthodox Europe had reasons not to follow. Russia ended up with one calendar for the state and another for the Church. In 1923, some Orthodox churches found a way to change the calendar without adopting Rome's. In 2023, the same choice became very concrete in Ukraine. And the thirteen-day gap itself isn't fixed.

Sources: Inter gravissimas (1582), Wikisource translation; Eusebius, Life of Constantine III; Socrates Scholasticus, Church History I; Dimitrijević et al., Journal of Astronomical History and Heritage (2008); Ukrainian World Congress, Kyiv Independent, Vatican News and RFE/RL (2023). Calendar dates calculated from Julian Day Numbers.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-do-christians-celebrate-christmas-on-different-days/

CHAPTERS
00:00 Two Orthodox cities, two days
00:17 Who has the wrong day?
00:40 A better question
00:55 Caesar's calendar and eleven minutes
01:36 Why it mattered: Easter
02:12 The Pope deletes ten days
02:59 An order from Rome
03:40 Why the Orthodox said no
04:18 Russia's two calendars
05:08 The 1923 reform
05:55 Back to Athens and Moscow
06:15 New Christmas, old Easter
06:54 Ukraine, 2023
07:26 The gap isn't fixed
07:58 The Christmas that keeps moving

Archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Všech šest archivních snímků je public domain (`CREDITS.md`), povinná
> atribuce žádná není. Řádek s odkazem na web doplňuje `tools/odkaz_web.py --repo --jen 205`.
> Kapitoly ze scén S01, S04, S07, S09, S14, S19, S25, S30, S35, S42, S49, S51, S56, S61, S67
> (začátky z `work/timing.json`, dolů); S55 kapitolu nemá, měla by 9 s a YouTube chce aspoň 10.

---

## 3. Náhled

**T1 — trhací kalendář se 7. lednem a červenou ozdobou.** `CHRISTMAS` / `IN JANUARY?`. Varianta **T, mimo pokus**;
původ v `thumbnail/PUVOD.md`. Nahráno 2026-12-15.

---

## 4. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 60 z 69 scén kreslí kód, 6 archivních snímků je upravených jen barevně, 3 scény SDXL (S14, S30, S55) jsou malované ilustrace, ne fotorealismus. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

Karty žádné.

---

## 5. Tagy

```
why is Orthodox Christmas on January 7, Orthodox Christmas, Christmas on 7 January, Julian calendar,
Gregorian calendar, Revised Julian calendar, calendar reform, Pope Gregory XIII, 1582 calendar,
leap year rule, Orthodox Easter, Council of Nicaea, Milutin Milankovic, October Revolution November,
Ukraine Christmas December 25, Old Calendarists, history of the calendar, Christmas history,
history explained, there's more to it
```

---

## 6. Playlist

**`legacy`** + **`spolecnost`** — potvrdil uživatel 2026-12-15, vloženo `playlisty.py`.

---

## 7. Komentář kanálu (otázka ze S69)

Vloží `komentare.py` až po zveřejnění; připnout ručně:

```
When a tradition and the Sun drift apart, which one should a calendar follow? And why?
```
