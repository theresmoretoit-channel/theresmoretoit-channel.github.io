# YouTube — 185 „Why Does Neptune Have the Fastest Winds in the Solar System?“

Stav: **nahráno (soukromé), všechno přes API hotové (metadata, náhled C2, 13 lokalizací, 15 stop titulků, playlist); zbývají ruční kroky ve Studiu.** Draft 3 schválen 2026-12-03, `script 0.4.md` = `script.md` (0.3 + S08 *gives off*), 59 scén, 7:48.

| | |
|---|---|
| ID videa | `8waPHON_gFU` — https://youtu.be/8waPHON_gFU (MP4 nahráno ručně 2026-12-03; metadata `nahraj.py --k-videu`, playlist `vesmir`) |
| master | `render/final-en-185.mp4` (herní PC, 468,2 s, 1920×1080, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — C2 `WIND` / `AT -200°C?`, ojíněný anemometr; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S58–S59 (od 7:28), viz níž |
| karty | žádné (scénář neodkazuje na starší video) |
| playlist | **`vesmir`**, na konec |
| komentář kanálu | otázka ze S59, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/185-why-does-neptune-have-the-fastest-winds
python tools/odkaz_web.py --repo --jen 185                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=8waPHON_gFU --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 185                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Does Neptune Have the Fastest Winds in the Solar System?
```

---

## 2. Popis

```
Neptune gets about nine hundred times less sunlight than Earth, and the tops of its clouds are colder than minus two hundred degrees Celsius. Yet its clouds race around the planet at up to two thousand kilometres an hour: the fastest winds ever measured in our Solar System. Weather needs energy. So where does Neptune get it?

This video starts with the clue Voyager 2 brought back in 1989: Neptune gives off more than twice the energy it receives from the Sun. Then it checks whether that heat can really explain the wind: how you measure wind on a planet with no ground, why Jupiter has far more energy and far slower winds, what Neptune's gravity tells us about how deep the winds go, and how new measurements of Uranus in 2025 changed the puzzle.

Sources: Pearl & Conrath, The albedo, effective temperature, and energy balance of Neptune, as determined from Voyager data, Journal of Geophysical Research (1991); Limaye & Sromovsky, Winds of Neptune: Voyager observations of cloud motions, Journal of Geophysical Research (1991); Helled, Anderson & Schubert, Uranus and Neptune: Shape and rotation, Icarus (2010); Kaspi et al., Atmospheric confinement of jet streams on Uranus and Neptune, Nature (2013); Li et al., Less absorbed solar energy and more internal heat for Jupiter, Nature Communications (2018); Pearl et al., The albedo, effective temperature, and energy balance of Uranus, as determined from Voyager IRIS data, Icarus (1990); Peixoto & Oort, Physics of Climate (1992); Aurnou, Heimpel & Wicht, Icarus (2007); Irwin et al., Monthly Notices of the Royal Astronomical Society (2025); Wang et al., Geophysical Research Letters (2025).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-does-neptune-have-the-fastest-winds/

CHAPTERS
00:00 The fastest wind, the faintest sunlight
00:41 A clue from Voyager 2
01:17 How do you measure wind with no ground?
02:46 The energy doesn't add up
03:13 Jupiter and Uranus
03:49 A better question
04:04 How Earth's wind loses its energy
04:47 Nothing to brake against
05:03 How deep do the winds go?
05:34 Weaker brakes?
06:16 Other explanations
06:47 Uranus gets warmer
07:12 One flyby, long ago

IMAGE CREDITS
Archive images: NASA/JPL and NASA/JPL-Caltech, public domain.
```

> **Blok se kopíruje CELÝ.** Všech pět archivních snímků (S02, S07, S14, S28, S57) je z NASA
> Image and Video Library (NASA/JPL, NASA/JPL-Caltech), volné dílo — žádná povinná atribuce
> `CC BY*`, řádek s kredity je zdvořilost.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 185` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S06, S12, S22, S26, S31, S33, S39, S42, S46, S51, S55, S57
> (`work/timing.json`, zaokrouhleno dolů), je jich 13, první na 00:00, nejkratší 15 s
> (S31 → S33, 229,0 → 244,8 s). Zdroje z `factcheck.md`, jen primární (CSMonitor, NASA a tiskovou
> zprávu UH vynechávám); u Aurnou 2007, Irwin 2025 a Wang 2025 bez názvu práce, protože ho fact check
> neověřil. Popis neprozrazuje pointu S48 a S58 (slabší brzdy), vyjmenuje cesty, kterými video
> jde, ne kam dojde. Britský pravopis (*kilometres*) jako hlas.

---

## 3. Náhled

**Chybí obrázek.** Zadání se třemi koncepty je v `thumbnail/PROMPT.md` (doporučený C2: ojíněný
anemometr, `WIND` / `AT -200°C?`). Nesmí prozradit odpověď (slabší brzdy, ne silnější motor).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
**Nahrávat až po zapracování Codexu** (viz `notes.md`).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne** — 53 z 59 scén kreslených kódem, 5 archivních snímků NASA upravených jen barevně (S02, S07 model Voyageru, S14 Velká tmavá skvrna, S28 Uran, S57 srpky Neptunu a Tritonu), jediná SDXL scéna S13 (malovaná oblačná paluba bez povrchu, ne konkrétní místo). Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **7:28** (stopáž 468,2 s; S58 začíná 7:22, S59 7:35). `zaver_check`: S58 a S59 OK, prvky
**nahoru** (dole je titulek). Dlaždice: „nejlepší pro diváka“, případně 167 nebo 165 z playlistu `vesmir`.

---

## 6. Tagy

```
Neptune, Neptune winds, why does Neptune have the fastest winds, fastest winds in the solar system,
Voyager 2, Great Dark Spot, Uranus, ice giants, planetary atmospheres, internal heat, jet stream,
Hubble, Jupiter, planetary science, astronomy explained, science explained, there's more to it
```

---

## 7. Playlist

**`vesmir`** na konec (za 171). Dopsat do `playlisty.json` hned po nahrání.

---

## 8. Komentář kanálu (otázka ze S59)

Je v `pripnute-komentare.md`:

```
What if Earth's atmosphere had far fewer ways to lose its energy? How different do you think our weather would be?
```
