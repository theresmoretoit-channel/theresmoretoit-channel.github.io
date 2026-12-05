# YouTube — 189 „Why Is Most of the World's Steel Still Made the 1952 Way?“

Stav: **naplánováno na 2026-12-05 21:00** (`39u-WU29kDc`) — metadata, náhled C1, 13 lokalizací, 15 stop titulků, playlist `legacy`.
Ručně ve Studiu hotovo: závěrečná obrazovka, americká stopa, plán. Komentář vloží `yt-komentare.timer` po vydání, připnout ručně. `script.md` (= `script 0.5.md`), 67 scén, 10:24.
Shorty 01–03 zvlášť (`shorts/189-…/`), až po dlouhém videu.

| | |
|---|---|
| ID videa | `39u-WU29kDc` — https://youtu.be/39u-WU29kDc |
| master | `render/final-en-189.mp4` (herní PC 2026-12-05, 624,08 s, dekóduje se celý); 18 animací |
| náhled | `render/thumbnail.jpg` — C1 `STEEL` / `STILL 1952?`; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (čeština schválena 2026-12-05) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S65–S66 (od 10:04), prvky **nahoru** (dole je titulek) |
| karty | žádné |
| playlist | **`legacy`**, za 187 — potvrdil uživatel, v `playlisty.json` |
| komentář kanálu | otázka ze S66, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/189-why-is-most-of-the-worlds-steel-still-made-the-1952-way
python tools/odkaz_web.py --repo --jen 189                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=39u-WU29kDc --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 189                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Is Most of the World's Steel Still Made the 1952 Way?
```

> Wh-otázka, 57 znaků. Titul i slug navrhl uživatel; *Most* platí — konvertor dělá 69,4 % světové
> oceli (worldsteel, WSIF 2026, viz `factcheck.md`).

---

## 2. Popis

```
Every second, the world makes nearly sixty tonnes of steel, and about forty of those tonnes come out of one kind of vessel: a giant tilting pot with a pipe lowered into it, blowing pure oxygen faster than the speed of sound. No fuel goes in, and the metal heats itself. The design took its modern form in 1952, in Linz, Austria. Since then we've had jumbo jets, the microchip and the internet, and most of the world's steel is still made the same way. A cleaner method is more than a century old, and in America it has already won. So why hasn't the rest of the world switched?

This video looks at what steel actually is, how Henry Bessemer's blast of air and the slow open hearth gave way to pure oxygen, what happens inside a converter, why one country makes two thirds of all converter steel on Earth, what old cars and copper wiring have to do with it, and what hydrogen could change. Then it goes back to Linz.

Sources: worldsteel, World Steel in Figures 2021–2026 and Sustainability Indicators 2025; L. Holappa, Historical overview on the development of converter steelmaking, Mineral Processing and Extractive Metallurgy (2019); US EPA, AP-42 §12.5 Iron and Steel Production; USGS, Mineral Commodity Summaries 2026; IEA, Iron and Steel Technology Roadmap; M. Daehn, A. Cabrera Serrenho, J. Allwood, Environmental Science & Technology (2017); CREA, China steel industry decarbonisation review (2026); voestalpine.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-is-most-of-the-worlds-steel-still-made-the-1952-way/

CHAPTERS
00:00 Sixty tonnes every second
00:47 Why it took over
01:29 What steel really is
01:53 Bessemer's blast of air
02:15 Making oxygen cheap
03:09 Linz, 1952
03:32 Inside the converter
04:54 The electric furnace
05:19 Where the world splits
06:01 Why China doesn't switch
07:22 Iron from ore
08:09 Not quite a fair comparison
08:30 Iron from hydrogen
09:18 Back to Linz

IMAGE CREDITS
Práce na martinské peci — Viktor Mácha, CC BY-SA 4.0
LD-Tiegel, Technisches Museum Wien — Wolfgang Sauber, CC BY-SA 3.0
Tapping of liquid steel from BOF — Mohanrajnp, CC BY-SA 3.0
Electric arc furnace, ProfilARBED Differdange (ECSC Financial report 1996) — European Coal and Steel Community, CC BY-SA 4.0
Pile of scrap cars — Carolyn Williams, CC BY 2.0
Koksgasometer bei Nacht, voestalpine Linz, 2026 — Aciarium, CC BY 4.0
LD Converter, voestalpine Stahl Donawitz, 2023-08 — Aciarium, CC BY 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/2.0, creativecommons.org/licenses/by/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímků je sedm: S18 (Mácha), S25 (Sauber), S33 (Mohanrajnp),
> S36 (ECSC), S44 (Williams), S61 a S62 (Aciarium). S16 (Bessemerův konvertor) je public domain.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 189` — ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S13, S16, S19, S25, S27, S36, S38, S43, S51, S55, S57, S61
> (`work/timing.json`, zaokrouhleno dolů), 14 kapitol, první na 00:00, nejkratší 21 s (S55 → S57).
> **Popis neprozrazuje odpověď** (konvertor je připoutaný k vysoké peci a šrotu je málo):
> „old cars and copper wiring“ a „one country“ jen naznačují cestu, kapitola je *Iron from ore*.
> Zdroje podle `factcheck.md`: primární data a odborné články; Wikipedie a Asianometry ne.
> Britský pravopis jako hlas.

---

## 3. Náhled

**C1** `STEEL` / `STILL 1952?` — konvertor nalévá ocel do pánve (ChatGPT podle `thumbnail/PROMPT.md`,
původ a otisky v `thumbnail/PUVOD.md`). Neprozrazuje vysokou pec ani šrot.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
**Nahrávají se až po Codexu** nad všemi 12 dalšími překlady.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 57 ze 67 scén je kreslených kódem; 2 SDXL (S27, S60) jsou malované ilustrace podle kotvy stylu (*painterly editorial illustration*), ne fotorealismus. Osm archivních snímků upravených jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:04** (stopáž 624,1 s; S65 začíná 9:58, S66 s otázkou do komentářů 10:11). `zaver_check`
hlásí S65 i S66 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **169 *Why Aren't Planes
Faster Than in the 1970s?*** (týž žánr „staré a pořád to jede“), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
steelmaking, basic oxygen steelmaking, LD process, Linz-Donawitz, oxygen converter, blast furnace,
electric arc furnace, open hearth furnace, Bessemer process, steel recycling, scrap steel,
green steel, hydrogen steel, China steel, voestalpine, history of technology, there's more to it
```

---

## 7. Playlist

**`legacy`** (*Legacy Tech — The Old Systems Still Running Everything*), na konec (za 187). Zapsáno a vloženo.

---

## 8. Komentář kanálu (otázka ze S66)

Zapsáno v `pripnute-komentare.md`:

```
Cleaner steel costs more. Who should pay for it: the steelmakers, governments, or all of us, through higher prices?
```
