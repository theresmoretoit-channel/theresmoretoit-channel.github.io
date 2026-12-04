# YouTube — 181 „What If Someone Is Studying Earth?“

Stav: **MP4 nahrané ručně** (2026-12-04, uživatel). Draft schválen 2026-12-03, `script 0.6.md` = `script.md`,
87 scén, 11:07. Překlady 13 jazyků po Codexu hotové. Master hotový 2026-12-04 (herní PC).
Náhled C1 dodán a nahrán 2026-12-04.

| | |
|---|---|
| ID videa | `exspz7aw7GM` |
| master | `render/final-en-181.mp4` (11:07, herní PC 2026-12-04; shorty 01–03 `short-181-NN-…-titulky.mp4`) |
| náhled | `render/thumbnail.jpg` — C1 `WATCHING EARTH` / `WOULD WE NOTICE?`, stroj s čočkou před Zemí; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex na všech 13 přeložených) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S85–S87 (od 10:46), prvky **nahoru** |
| karty | **180** (*How Will We Explore Alien Worlds?*) u S01 (0:00–0:15) — video na něj navazuje |
| playlist | **`vesmir`**, hned za 180 |
| komentář kanálu | otázka ze S87, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, karta na 180, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/181-what-if-someone-is-studying-earth
python tools/odkaz_web.py --repo --jen 181                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=exspz7aw7GM --bez-titulku   # 100 (bez náhledu projde)
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 181                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-181-what-if-someone-is-studying-earth'
```

---

## 1. Titul

```
What If Someone Is Studying Earth?
```

> Pracovní titul a slug sedí (wh-otázka, 34 znaků). Odpověď (nevíme, a co by bylo dokladem) v titulu není.

---

## 2. Popis

```
Suppose we one day send an autonomous probe to another star, and it finds a living planet. It doesn't land and it doesn't say hello. It just watches and measures. Now turn that around: if someone else built a machine like that long ago and it found Earth, would we even recognise it?

This isn't a video about flying saucers. It's a thought experiment that keeps three things apart: what has really been observed, what remains unexplained, and what is only hypothesis. It looks at what a probe would want to learn about a technological civilisation and where it would look, the drone incidents the Pentagon's AARO has listed near American nuclear sites, the 1980 Rendlesham Forest case and the ordinary explanations for several of its strangest details, why an interesting place can make an extraordinary explanation feel more likely than it is, the probes the astronomer Ronald Bracewell proposed in 1960, and what it would actually take to show that something was an alien probe.

Sources: AARO, Consolidated Annual Reports on UAP for fiscal years 2024 and 2025; AARO, Report on the Historical Record of U.S. Government Involvement with UAP, Volume I (2024); Lt Col Charles Halt, memo "Unexplained Lights" (13 January 1981), The National Archives; Ian Ridpath, The Rendlesham Forest UFO Case (the memo, witness statements, Halt's tape, the Orford Ness lighthouse, the fireball, the radiation readings, police records); David Clarke, Rendlesham Forest UFOs; Hansard, written answers (1996, 1997); R. N. Bracewell, Communications from Superior Galactic Communities, Nature 186 (1960).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-if-someone-is-studying-earth/

CHAPTERS
00:00 A probe at another star
00:52 Designing the probe
01:55 Where would it look?
02:54 What the Pentagon has recorded
03:57 Rendlesham Forest, 1980
05:08 Ordinary explanations
06:36 What would a probe need?
07:38 Bracewell probes
08:07 Back to reality
09:05 What would count as proof?
09:34 A quieter first contact

IMAGE CREDITS
Cooling towers of Dukovany Nuclear Power Plant — Jiří Sedláček, CC BY-SA 4.0
Supposed UFO landing site, Rendlesham Forest — Simon Leatherdale (geograph.org.uk), CC BY-SA 2.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by-sa/2.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Povinné atribuce (`CC BY-SA`) jsou uvnitř: S22 Dukovany (Sedláček),
> S36 Rendlesham (Leatherdale). S23 Minuteman III je volné dílo.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 181` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S10, S19, S28, S35, S43, S52, S60, S64, S72, S76 (`work/timing.json`,
> zaokrouhleno dolů), je jich 11, první na 00:00, nejkratší 29 s (S60 → S64, S72 → S76),
> poslední 93 s. Zdroje podle `factcheck.md` [1]–[16]; Wikipedia [17] ne. Britský pravopis jako hlas.

---

## 3. Náhled

**Vybráno C1** (2026-12-04, první kolo): `render/thumbnail.jpg`, hranatý stroj s jedinou čočkou před
Zemí z oběžné dráhy, `WATCHING EARTH` / `WOULD WE NOTICE?`. Původ a otisky: `thumbnail/PUVOD.md`,
koncepty v `thumbnail/PROMPT.md`. `thumb_check`: jas 96,5, saturace 55, kontrast 92; ve 150 px čitelné
oba nápisy, Země i čočka.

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
| **byla použita AI** | **ne.** 82 z 87 scén je kreslených kódem. Tři archivní snímky (chladicí věže Dukovan, Minuteman III v silu, les Rendlesham) jsou upravené jen barevně. S65 a S79 jsou SDXL s malířskou kotvou stylu (noční pole s postavami zezadu, obecné městečko v noci), ne fotorealismus a ne konkrétní skutečné místo. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:46** (stopáž 666,6 s; S85 začíná 10:42, S87 je otázka do komentářů). `zaver_check` hlásí
S85–S87 OK, dole je titulek — prvky **nahoru**. Dlaždice: **180** (*How Will We Explore Alien
Worlds?*, předchozí díl), nebo „nejlepší pro diváka“.

---

## 6. Tagy

```
UFO, UAP, alien probe, AARO, Pentagon UAP report, drones near nuclear sites,
Rendlesham Forest incident, Charles Halt, Halt memo, Orford Ness lighthouse, Ian Ridpath,
Bracewell probe, Ronald Bracewell, extraterrestrial life, first contact, thought experiment,
extraordinary claims, science explained, there's more to it
```

---

## 7. Playlist

**`vesmir`** (*Space — Getting There, and Who Else Is Out There*), hned za 180 — tak to stojí
v `youtube.md` u 180. Zapsáno v `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S87)

Je v `pripnute-komentare.md`:

```
If a machine like that really were watching us, what do you think it would find most interesting about us?
```
