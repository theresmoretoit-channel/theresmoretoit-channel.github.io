# YouTube — 180 „How Will We Explore Alien Worlds?“

Stav: **podklady připravené** (2026-12-03). Draft 2 schválen 2026-12-03, `script 0.4.md` = `script.md`,
68 scén, 8:38. Překlady 13 jazyků po Codexu hotové. Master hotový 2026-12-04 (herní PC). **Čeká na ruční nahrání MP4.**

| | |
|---|---|
| ID videa | `le6AbTzzbuc` |
| master | `render/final-en-180.mp4` (8:38, herní PC 2026-12-04; shorty 01–03 týmž během, `short-180-NN-…-titulky.mp4`) |
| náhled | `render/thumbnail.jpg` — C1 `ALIEN WORLDS` / `WHO GIVES THE ORDERS?`, sonda před cizí planetou; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex na všech 13 přeložených) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu (přegenerovat, kdyby se měnil hlas) |
| závěrečná obrazovka | S66–S67 (od 8:18), prvky **nahoru** |
| karty | žádné (scénář na jiné video neodkazuje) |
| playlist | **`vesmir`** (*Space — Getting There, and Who Else Is Out There*), na konec — potvrdil uživatel, zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S67, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/180-how-will-we-explore-alien-worlds
python tools/odkaz_web.py --repo --jen 180                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=le6AbTzzbuc --bez-titulku   # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 180                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-180-how-will-we-explore-alien-worlds'
```

---

## 1. Titul

```
How Will We Explore Alien Worlds?
```

> Pracovní titul a slug sedí (wh-otázka, 33 znaků). Odpověď (autonomní stroje) v titulu není.

---

## 2. Popis

```
The nearest star system is just over four light-years away. Voyager 1, the fastest spacecraft leaving the Solar System, passed one light-day from Earth in November 2026, and at its speed the trip would take more than 70,000 years. So the first explorers of a planet around another star probably won't be people. They will be machines, and they will have to do something no spacecraft has ever done: run an entire scientific mission with no one to ask.

This video looks at how far the stars really are, what Breakthrough Starshot's gram-scale probes could and couldn't do, how much telescopes such as James Webb already learn from starlight alone, why a probe at another star would have to make its own decisions, what Mars rovers already decide for themselves, how a machine could keep going for centuries with no engineers to fix it, and the idea the astronomer Ronald Bracewell published in 1960.

Sources: NASA Science, Voyager 1 and "What Is a Light-Day?" (2026); NASA Voyager blog (2026); JPL Horizons ephemerides; Breakthrough Initiatives, Breakthrough Starshot (2016); NASA, Webb results for WASP-39 b and WASP-96 b (2022); Bell, Welbanks et al., Nature (2023); NASA, Habitable Worlds Observatory; NASA/JPL on Perseverance's AutoNav and Curiosity's AEGIS (2016); R. N. Bracewell, Communications from Superior Galactic Communities, Nature 186 (1960).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-will-we-explore-alien-worlds/

CHAPTERS
00:00 A world we want to know
00:43 Four light-years
01:36 Why not send people?
02:15 A probe that weighs a gram
02:48 Reading planets from their light
04:01 Who decides, so far from home?
04:50 Mars, the small version
05:48 Surviving alone
07:05 A mission without its makers
07:43 Bracewell probes

IMAGE CREDITS
Archive images: NASA/JPL-Caltech, NASA/JPL-Caltech/MSSS and NASA (James Webb Space Telescope), public domain.
```

> **Blok se kopíruje CELÝ.** Všechny čtyři archivní snímky (S09, S23, S25, S41) jsou NASA, volné
> dílo — žádná povinná atribuce `CC BY*`, řádek s kredity je zdvořilost.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 180` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S14, S19, S23, S32, S39, S45, S56, S63 (`work/timing.json`,
> zaokrouhleno dolů), je jich 10, první na 00:00, nejkratší 33 s (S19 → S23), poslední 55 s.
> Zdroje podle `factcheck.md` [1]–[13]; Wikipedia [14] (jen termín „Bracewell probe“) ne.
> Britský pravopis jako hlas.

---

## 3. Náhled

**Vybráno C1, druhé kolo** (2026-12-04): `render/thumbnail.jpg`, obecná sonda před cizí planetou
(tyrkysové oceány, okrové pevniny, měsíc), `ALIEN WORLDS` / `WHO GIVES THE ORDERS?`. První kolo
zamítnuto — planeta vypadala jako Země. Původ a otisky: `thumbnail/PUVOD.md`, koncepty v
`thumbnail/PROMPT.md`. `thumb_check`: jas 88/175, saturace 67, kontrast 88; ve 150 px čitelné
oba nápisy, planeta i sonda.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex proběhl na všech 13 přeložených jazycích a nálezy jsou zapracované (`notes.md`, „Překlady“).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 62 z 68 scén je kreslených kódem. Čtyři archivní snímky NASA (Voyager jako umělecká představa, selfie Perseverance a Curiosity, zrcadlo JWST) jsou upravené jen barevně. S05 a S46 jsou SDXL s malířskou kotvou stylu (hvězdné pole), ne fotorealismus a ne skutečné místo. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:18** (stopáž 518,4 s; S66 začíná 8:13, S67 je otázka do komentářů). `zaver_check` hlásí S66
i S67 OK, dole je titulek — prvky **nahoru**. Dlaždice: **181** (navazující díl o Zemi očima takové
sondy), jakmile vyjde; do té doby „nejlepší pro diváka“.

---

## 6. Tagy

```
alien worlds, exoplanets, interstellar travel, Alpha Centauri, Voyager 1, light-day,
Breakthrough Starshot, James Webb Space Telescope, Habitable Worlds Observatory,
autonomous spacecraft, AI in space exploration, Perseverance AutoNav, Curiosity AEGIS,
interstellar probe, Bracewell probe, Ronald Bracewell, space exploration explained, there's more to it
```

---

## 7. Playlist

**`vesmir`** (*Space — Getting There, and Who Else Is Out There*; popis výslovně zmiňuje
„whether we could ever reach another star“), na konec. Potvrdil uživatel 2026-12-04, zapsáno
v `playlisty.json`. Navazující 181 patří do téhož playlistu hned za něj.

---

## 8. Komentář kanálu (otázka ze S67)

Je v `pripnute-komentare.md`:

```
If a probe had to make its own decisions, years away from anyone who could correct it, what would you let it decide alone?
```
