# YouTube — 210 „How Could Deadly Radiation Feed Life on Europa?“

Stav: **nahráno 2026-12-19, soukromé** (popis, náhled, 13 lokalizací, 15 titulkových stop). Zbývají ruční kroky a zveřejnění. `script.md` 0.3, 57 scén, 498 s (8:18).

| | |
|---|---|
| ID videa | `gNJXi0zWCaw` |
| master | `render/final-en-210.mp4` |
| náhled | `render/thumbnail.jpg`, původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S55–S57, od 7:58, prvky **nahoru** |
| karty | žádné |
| playlist | **`vesmir`**, zařazeno 2026-12-19 |
| komentář kanálu | otázka ze S57, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/210-how-could-deadly-radiation-feed-life-on-europa
python tools/nahraj.py $V --k-videu=gNJXi0zWCaw --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 210                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-210-how-could-deadly-radiation-feed-life-on-europa'
```

---

## 1. Titul

```
How Could Deadly Radiation Feed Life on Europa?
```

> Wh-otázka, 47 znaků, z `project.json`, otázka ze S05. „Could“ je nutné: je to hypotéza.

---

## 2. Popis

```
The radiation on the surface of Jupiter's moon Europa is deadly to life as we know it. It breaks apart the molecules life is built from. But when it hits the ice, it also leaves oxygen and hydrogen peroxide behind, and something in the dark ocean below might be able to use them.

This video follows that oxygen down in three steps: how much is made, how much stays in the ice, and how much could ever reach the water. Along the way there are bacteria living almost three kilometres down in a South African gold mine, a number from NASA's Juno spacecraft that made one hopeful idea a lot smaller, and a way through the ice that so far exists only in a computer model.

A note on the details: nobody has found life on Europa, and nobody has seen oxygen reach its ocean. Juno's figure, about 12 kilograms of oxygen a second, give or take 6, was worked out from hydrogen escaping into space during a single flyby in 2022. The ice thickness, about 29 kilometres, give or take 10, is for the cold outer layer in one region, assuming pure water ice.

Sources:
J. R. Szalay et al., Oxygen production from dissociation of Europa's water-ice surface, Nature Astronomy (2024): https://doi.org/10.1038/s41550-024-02206-x
S. M. Levin et al., Europa's ice thickness and subsurface structure characterized by the Juno microwave radiometer, Nature Astronomy: https://doi.org/10.1038/s41550-025-02718-0
P. K. Byrne et al., Little to no active faulting likely at Europa's seafloor today, Nature Communications (2026): https://doi.org/10.1038/s41467-025-67151-3
T. A. Nordheim et al., Preservation of potential biosignatures in the shallow subsurface of Europa, Nature Astronomy (2018): https://doi.org/10.1038/s41550-018-0499-8
M. A. Hesse et al., Downward Oxidant Transport Through Europa's Ice Shell by Density-Driven Brine Percolation, Geophysical Research Letters (2022): https://doi.org/10.1029/2021GL095416
R. Greenberg, Transport Rates of Radiolytic Substances into Europa's Ocean, Astrobiology (2010): https://doi.org/10.1089/ast.2009.0386
L.-H. Lin et al., Long-Term Sustainability of a High-Energy, Low-Diversity Crustal Biome, Science (2006): https://doi.org/10.1126/science.1127376

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-could-deadly-radiation-feed-life-on-europa/

CHAPTERS
00:00 A deadly surface
00:26 Where the radiation comes from
00:55 Being safe isn't being fed
01:40 What radiation does to ice
02:21 A clue from a gold mine
03:17 Three questions
03:29 How much oxygen is made?
04:05 The hopeful estimate
04:35 Are there ways out?
05:07 How much stays in the ice?
05:21 The way down
06:19 And the hydrogen from below?
06:46 What we know so far
07:09 Europa Clipper is on its way
07:40 One ice shell, two opposite jobs
08:04 A question for you

IMAGE CREDITS
Mponeng gold mine — JMK, CC BY-SA 4.0, via Wikimedia Commons
NASA's Juno Mission Captures Images of Europa — NASA/JPL-Caltech/SwRI/MSSS, image processing: Kevin M. Gill, CC BY 3.0
Europa Ice Rafts — NASA/JPL/ASU
Europa Clipper's High-Gain Antenna Installed — NASA/JPL-Caltech
creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by/3.0
```

> **Blok se kopíruje CELÝ.** Povinnou atribuci mají S21 (CC BY-SA 4.0) a S34 (CC BY 3.0); S42 a S51 jsou snímky NASA.
>
> Kapitoly ze scén S01, S06, S10, S15, S20, S26, S27, S31, S34, S38, S39, S45, S48, S51, S54, S57
> (`work/timing.json`, zaokrouhleno dolů).

---

## 3. Náhled

Varianta **T, mimo pokus**, koncept T1 (`RADIATION` / `FEEDS LIFE?`), vybral uživatel. Původ a měření v `thumbnail/PUVOD.md`, zadání v `notes.md`.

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
| **byla použita AI** | **ne.** 53 z 57 scén je kresleno kódem, 4 archivní snímky (S21, S34, S42, S51) upravené jen barevně, žádná scéna SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **7:58** (stopáž 498 s; S55 začíná 7:49, S56 7:53, S57 s otázkou do komentářů 8:04).
Kresba je dole, horní polovina volná, prvky **nahoru**. Dlaždice: 167 (Venuše), nebo 091.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
how could deadly radiation feed life on Europa, Europa, Europa moon, Jupiter moon, life on Europa,
Europa ocean, Europa Clipper, Juno spacecraft, Jupiter radiation, radiolysis, subsurface ocean,
icy moons, ocean worlds, astrobiology, alien life, hydrogen peroxide, oxygen on Europa,
Mponeng gold mine, space explained, there's more to it
```

---

## 7. Playlist

**`vesmir`** (Space — Getting There, and Who Else Is Out There). Potvrdil uživatel 2026-12-19.

---

## 8. Komentář kanálu (otázka ze S57)

Vloží `komentare.py` až po zveřejnění (zdroj `pripnute-komentare.md`); připnout ručně:

```
If Europa's ocean turned out to have everything life needs, and nothing living in it, would that be a disappointment, or the more interesting answer?
```
