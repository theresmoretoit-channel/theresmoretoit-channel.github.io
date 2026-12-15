# YouTube — 206 „How Does the World Get 100 Million Christmas Trees?“

Stav: **nahráno 2026-12-14, zveřejnění naplánováno na 2026-12-15 16:00** (`ZULtrWp55ys`, `publishAt` ověřen z API): MP4 ručně, přes API metadata, lokalizace 13 jazyků, 15 titulkových stop, ASR smazán, náhled T1, playlist `bezne`. Draft smazán. **Zbývá:** po zveřejnění `komentare.py --jen 206` a připnout; ve Studiu americká stopa a závěrečná obrazovka (pokud ještě nejsou).
`script.md` (= `script 0.7.md`), 60 scén, 374,8 s (6:15).

| | |
|---|---|
| ID videa | `ZULtrWp55ys` |
| master | `render/final-en-206.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (sazenice s baňkou), varianta **T, mimo pokus**; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S62–S63 (od 5:55), prvky **nahoru** (`zaver_check` OK, dole titulek) |
| karty | žádné |
| playlist | **`bezne`**, vloženo 2026-12-14 |
| komentář kanálu | otázka ze S63, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/206-how-does-the-world-get-100-million-christmas-trees
python tools/odkaz_web.py --repo --jen 206                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=ZULtrWp55ys --bez-titulku  # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N, až po Codexu
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 206                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
How Does the World Get 100 Million Christmas Trees?
```

> Wh-otázka, 51 znaků, z `project.json`. Je to ústřední otázka videa (S60). Odpověď (nezíská je
> za pár týdnů, ale za deset let, jeden odhad po druhém) titul neprozradí.

---

## 2. Popis

```
Every December, people in the United States and Europe alone buy more than a hundred million real Christmas trees, almost all of them within a few weeks. But each of those trees took eight to twelve years to grow. So the one in your living room is really a guess, made about ten years ago, about how many people would want a tree this December.

This video follows that guess from the start. Most of Europe's trees are Nordmann firs, and most of their seed still comes from one mountain region of Georgia, where local men climb the old firs every autumn to pick the cones by hand. The seeds grow into seedlings in Danish nurseries, then spend years in the field, pruned into that perfect cone shape. Then the harvest happens all at once: Denmark exports more than nine million trees in about five weeks. And when the guess is wrong, as it was in the United States after the 2008 financial crisis, the shortage only shows up years later.

Sources: National Christmas Tree Association (NCTA); USDA ERS and NASS Oregon (2023); BASF Agricultural Solutions; National Geographic (2017); Landbrug & Fødevarer (2025); Danish Agency for Agriculture and Fisheries; Destatis (2025, 2026); hub.brussels / AWEX (2022); NOAA drought.gov (2018); WGBH / NPR (2017); WOSU (2012); Daily Astorian (2016); FVA Baden-Württemberg; University of New Hampshire and Oregon State University Extension.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-does-the-world-get-100-million-christmas-trees/

CHAPTERS
00:00 A guess made ten years ago
00:25 How many trees?
00:47 Weeks to sell, years to grow
01:07 The Nordmann fir
01:25 Seeds from Georgia
01:38 Climbing for the cones
02:06 From cone to seedling
02:33 A shape made by pruning
02:50 Farmed, not wild
03:05 Denmark, the tree exporter
03:36 Everything at once
04:04 When the guess is wrong
04:36 The gap reaches the market
05:04 How growers protect themselves
05:24 Too many trees
05:42 So how does the world do it?

IMAGE CREDITS
Abies nordmannia Zweig Detailaufnahme — Simon A. Eugster, CC BY-SA 3.0
Abies fraseri plantation — Soil-Science.info (USDA NRCS), CC BY 2.0
Geschlagene Nordmanntannen — 4028mdk09, CC BY-SA 3.0
Hunter's Tree Farm - baling a tree 03 — Joe Mabel, CC BY-SA 3.0
Baumverfütterung2011 Foto Gerhard Fally — MTSWien, CC BY-SA 3.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/2.0, creativecommons.org/licenses/by-sa/3.0
```

> **Blok se kopíruje CELÝ.** Všech pět archivních snímků (S16, S28, S39, S41, S59) je `CC BY*`
> podle `sources.json`, žádný public domain, proto chybí věta o public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 206`, ručně se nepíše.
>
> Kapitoly ze scén S01, S06, S10, S14, S18, S21, S25, S30, S33, S35, S39, S44, S51, S55, S58, S60
> (`work/timing.json`, začátky scén, zaokrouhleno dolů). 16 kapitol, první na 00:00, nejkratší
> 13 s (S18 → S21, 1:25 → 1:38). Kapitola „Farmed, not wild“ začíná S33 (pointa tvaru) a nese
> i S33b; od S33b by měla jen 9,6 s, YouTube chce aspoň 10 s.
>
> Popis drží výhrady scénáře: „in the United States and Europe alone“ (světová statistika
> neexistuje, S06), Dánsko „more than nine million“ vyvezeno z 11 mil. (2024, S35–S36), sezóna
> „about five weeks“ (S40). Zdroje podle `factcheck.md`. Letopočet „this December“ je nadčasový
> jako scénář.

---

## 3. Náhled

**T1 — sazenice jedle s červenou baňkou.** Nadpis `CHRISTMAS`, otázka `WHEN WAS IT PLANTED?`.
Varianta **T, mimo pokus**; dodaný obrázek, úpravy a měření v `thumbnail/PUVOD.md`. Koncepty T1–T3 jsou
v `notes.md`, „Náhled — koncepty T“. Nahráno `thumbnails.set` 2026-12-14.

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
| **byla použita AI** | **ne.** 53 ze 60 scén je kresleno kódem; 2 scény SDXL (S18, S21) jako malované ilustrace díky kotvě stylu, ne fotorealismus; 5 archivních snímků (S16, S28, S39, S41, S59) upravených jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **5:55** (stopáž 374,8 s; S62 začíná 5:52, S63 s otázkou do komentářů 5:58).
`zaver_check` hlásí S62–S63 OK, dole je titulek, takže prvky **nahoru**. Dlaždice:
„nejlepší pro diváka“.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
how does the world get 100 million christmas trees, christmas trees, real christmas tree,
christmas tree farm, nordmann fir, christmas tree industry, christmas tree shortage,
where do christmas trees come from, how long does a christmas tree take to grow,
Denmark christmas trees, Georgia Racha cone pickers, Fair Trees, christmas tree seeds,
christmas tree pruning, supply and demand, economics explained, science explained,
there's more to it
```

---

## 7. Playlist

**`bezne`** — potvrdil uživatel 2026-12-14, vloženo `playlisty.py`.

---

## 8. Komentář kanálu (otázka ze S63)

Vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Ten years of growing, for a few weeks in a living room, a hundred million times a year. Is a real Christmas tree a tradition worth keeping, or a waste you'd rather ban?
```
