# YouTube — 177 „How Does Lightning Actually Work?“

Stav: **nahráno** (2026-11-30, MP4 ručně ve Studiu). Přes API nastavení, popis, tagy, náhled, lokalizace 13, titulky 15 stop (ASR nebyl). **Playlist čeká na rozhodnutí uživatele.** Draft 2 schválený uživatelem 2026-11-30,
`script 0.6.md` = `script.md`, 68 scén, 9:19.

| | |
|---|---|
| ID videa | `IWTB_VzXg64` — https://www.youtube.com/watch?v=IWTB_VzXg64 |
| master | `render/final-en-177.mp4` (.207, 425 s renderu, 559,3 s, 1920×1080, −14,0 LUFS, peak −1,2 dB, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — C1 (`LIGHTNING` / `HOW DOES IT START?`) přes obrázkový nástroj, viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S65–S67 (od 08:59), **horní polovina** (níž) |
| karty | žádné |
| playlist | návrh **`fyzika`** (potvrdit) |
| komentář kanálu | otázka ze S67, v `pripnute-komentare.md`; vloží timer po zveřejnění |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/177-how-does-lightning-actually-work
python tools/nahraj.py $V --k-videu=IWTB_VzXg64 --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 177                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-177-how-does-lightning-actually-work'
```

---

## 1. Titul

```
How Does Lightning Actually Work?
```

---

## 2. Popis

```
Somewhere on Earth, lightning flashes about 45 times a second. Each bolt heats the air to about 30,000 degrees Celsius in millionths of a second. And yet the electric fields measured inside thunderclouds are several times too weak to start an ordinary spark.

This video follows one bolt from the very beginning. How colliding hail and ice crystals charge a cloud, why lightning zigzags and branches, why the brightest part of the flash travels upwards, why thunder rumbles instead of just going bang, and how to count how far away it was. Then back to the step the cloud seems too weak to take: ice crystals, particles from deep space, and a NASA satellite that went looking for gamma rays from the universe and found them coming from thunderstorms. And at the end, something stranger: a glowing ball on a night flight in 1963, and the first spectrum of natural ball lightning, recorded in 2012.

Sources: Christian et al., Global frequency and distribution of lightning as observed from space by the Optical Transient Detector, Journal of Geophysical Research (2003); Saunders, ICAE 2014 (charge separation in thunderclouds); Luque et al. (2020), laboratory charging of graupel; Idone & Orville (1982), return stroke velocities; Gurevich & Zybin, Runaway breakdown and the mysteries of lightning, Physics Today (2005); Dwyer & Uman, The physics of lightning, Physics Reports (2014); Fishman et al., Discovery of Intense Gamma-Ray Flashes of Atmospheric Origin, Science (1994); Rison et al., Nature Communications (2016); Pasko et al., Photoelectric Effect in Air Explains Lightning Initiation and Terrestrial Gamma Ray Flashes, JGR Atmospheres (2025); Jennison, Ball Lightning, Nature (1969); Abrahamson & Dinniss, Nature (2000); Cen, Yuan & Xue, Observation of the Optical and Spectral Characteristics of Ball Lightning, Physical Review Letters (2014); Poelman et al., NHESS (2021); NOAA National Severe Storms Laboratory; U.S. National Weather Service; NOAA JetStream; Hong Kong Observatory.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-does-lightning-actually-work/

CHAPTERS
00:00 Lightning, 45 times a second
00:42 Where a cloud gets its charge
01:59 Too weak to make a spark
02:42 Feeling its way down
03:21 The ground answers
03:52 The return stroke goes up
04:34 Thunder, and why it rumbles
05:12 How far away was it?
05:32 How does it start at all?
05:45 Idea one: ice
06:13 Idea two: particles from space
06:45 Gamma rays from thunderstorms
07:36 Ball lightning
08:15 A spectrum at last
09:00 One thing, or several?

IMAGE CREDITS
Lightning — C. Clark, NOAA, public domain
Lightning striking the Empire State Building — NOAA Photo Library, public domain
Compton Gamma Ray Observatory on the Shuttle Atlantis' robot arm — NASA, public domain
via Wikimedia Commons
```

> **Blok se kopíruje CELÝ.** Všechny tři archivní snímky (S02, S27, S52) jsou volné dílo vlády USA,
> atribuce není povinná, uvedená je ze slušnosti. V `sources.json` žádné `CC BY*`.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 177` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S15, S20, S25, S29, S34, S41, S43, S45, S48, S52, S56, S60, S66
> (`work/timing.json`, zaokrouhleno dolů), je jich 15, první na 00:00, nejkratší 13 s (S43 → S45).
> Zdroje z `factcheck.md`, sekce „5. Sources“. Popis neprozrazuje pointu S55 (že se neví, co blesk
> spouští) — říká jen, že k té otázce video vede. Kulový blesk v popisu i kapitolách je, protože je
> to vyhledávané téma (Petrovovo video) a ve videu přichází jako nová otázka, ne jako odpověď.

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept C1, dodal uživatel 2026-11-30 (`thumbnail/c1-chatgpt.png`). Nesmí prozradit odpověď — tedy ani zpětný výboj nahoru,
ani že start blesku je nevyřešený; nese ho otázka „jak to vůbec funguje“.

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
| **byla použita AI** | **ne**. 62 ze 68 scén je kreslených kódem, 3 archivní snímky upravené jen barevně (S02 blesk NOAA, S27 blesk do Empire State Building, S52 observatoř CGRO na raménku raketoplánu). S06, S40 a S57 jsou malované ilustrace ze SDXL (bouřkový mrak nad plání, vzdálená bouřka, vršky mraků v noci z výšky), ne skutečné místo ani událost — S57 doprovází Jennisonův let, ale letadlo ani konkrétní let nezobrazuje. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **08:59** (stopáž 559,3 s; S65 začíná 08:53, S66 09:00, S67 09:06). `zaver_check` hlásí
S65–S67 OK, spodní rohy jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh
**176 *What Happens When Lightning Hits a Plane?*** (S57–S58 na ni navazuje Jennisonovým letem),
druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
how does lightning work, lightning, how lightning forms, thunder, why does thunder rumble,
thunderstorm, stepped leader, return stroke, lightning initiation, runaway electrons, terrestrial
gamma ray flash, cosmic rays, ball lightning, atmospheric electricity, graupel, science explained,
physics explained, there's more to it
```

---

## 7. Playlist

Návrh **`fyzika`** (vedle 159 a 168); alternativa `bezne` vedle 176. **Potvrdí uživatel.**

---

## 8. Komentář kanálu (otázka ze S67)

```
Which do you think we'll explain first: how lightning starts, or what ball lightning really is?
```
