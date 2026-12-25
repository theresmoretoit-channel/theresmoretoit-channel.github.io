# YouTube — 200 „Why Do Moths Fly Around Lights?“

Stav: **nahráno 2026-12-13, vychází 2026-12-23 21:00** (posunuto 2026-12-14 o den kvůli 204) (`bTmi4czr28s`): nastavení, popis, náhled T2, 15 titulkových stop. 13 lokalizací, playlist `zeme`. Ve Studiu naklikáno (závěrečná obrazovka, americká stopa). Zbývá po zveřejnění: připnout komentář, web. `script.md` (= `script 0.5.md`), 73 scén, 623,9 s (10:24).

| | |
|---|---|
| ID videa | `bTmi4czr28s` |
| master | `render/final-en-200.mp4` (herní PC, 3× supersampling) |
| náhled | `render/thumbnail.jpg` — varianta **T2** (`thumbnail/t2-mura.png`, `PUVOD.md`); koncepty v bodě 3 |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex `high` nad všemi překlady 2026-12-13, poslech češtiny bez nálezů) |
| americká stopa | `render/audio-en-US.m4a` (`script.en-US.md` není potřeba), ručně ve Studiu |
| závěrečná obrazovka | S71–S73 (od 10:04), prvky **nahoru** (`zaver_check` OK, dole je titulek) |
| karty | žádné |
| playlist | **`zeme`** (potvrdil uživatel 2026-12-13) |
| komentář kanálu | otázka ze S73, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/200-why-do-moths-fly-around-lights
python tools/odkaz_web.py --repo --jen 200                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 200                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Do Moths Fly Around Lights?
```

> Wh-otázka, 31 znaků, vybral uživatel 2026-12-12. Odpověď (dorzální reakce, záda ke světlu)
> je až v S24–S34; popis ani náhled ji neprozrazují.

---

## 2. Popis

```
You switch on a light outside on a summer night, and before long moths are circling it. Some of them will still be there at midnight, going round and round the same bulb. It looks like the simplest thing in nature: insects love light. But that isn't what's happening.

For more than a century, three explanations became famous: the warmth of the flame, a moon compass gone wrong, and a bright light that looks like a way out into open sky. In 2024, researchers took high-speed cameras to a cloud forest in Costa Rica and filmed what insects actually do around a lamp. This video follows that investigation, and then asks a different question: if a lamp gathers food in the same place every night, who's eating? Spiders on a footbridge in Vienna, an invading gecko on Pacific islands, and two kinds of bats for which the same streetlight is either a buffet or a wall. And finally, what lamps do to meadows and hedgerows, and what would actually help.

Sources: S. T. Fabian et al., Nature Communications (2024); G. Eisenbeis, Verhandlungen Westdeutscher Entomologentag (2000); A. M. Heiling, Behavioral Ecology and Sociobiology (1999); K. Petren, D. T. Bolger, T. J. Case, Science (1993); K. Petren, T. J. Case, PNAS (1998); E. L. Stone et al., Current Biology (2009), Global Change Biology (2012); E. Knop et al., Nature (2017); D. H. Boyes et al., Science Advances (2021); F. Altermatt, D. Ebert, Biology Letters (2016); C. C. M. Kyba et al., Science (2023); M. Dietenberger et al., Communications Biology (2024).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-do-moths-fly-around-lights/

CHAPTERS
00:00 A summer night
00:35 Three suspects
01:48 Into the cloud forest
02:33 What the cameras saw
03:05 Which way is up
04:29 A light shining upwards
04:55 Less a magnet than a trap
06:06 Who's eating?
07:08 Bats: a buffet or a wall
08:02 Beyond the lamp
09:04 What would actually help
09:52 The brightest thing in its world

IMAGE CREDITS
Monteverde bosque — Haakon S. Krohn, CC BY-SA 3.0
20220713 Larinioides sclopetarius 03 — Flocci Nivis, CC BY 4.0
Hemidactylus frenatus 9701 — Vengolis, CC BY-SA 4.0
Lesser horseshoe bat PT — João Manuel Lemos Lima, CC BY 4.0
Great tit feeding a chick in a natural hole in an elder bush — Rosember, CC BY-SA 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/4.0, creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky podle `sources.json`: všech pět archivních (S14, S48,
> S49, S54, S62), žádný public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 200`, ručně se nepíše.
>
> Kapitoly ze scén S01, S05, S13, S18, S24, S35, S38, S45, S52, S58, S65, S70 (`work/timing.json`,
> začátky scén, zaokrouhleno dolů). 12 kapitol, první na 00:00, nejkratší 26 s (S35 → S38),
> poslední 31 s do konce.
>
> **Popis neprozrazuje odpověď** (dorzální reakce): vyjmenuje tři staré podezřelé a pokus, ne výsledek.
> Zdroje podle `factcheck.md` a `research.md` (jen [P]; Rydell & Racey 1995 nečten, číslo
> přes Stone 2012). Britský pravopis jako hlas.

---

## 3. Náhled

**Varianta T** (200 je sudé; pokus S/T neběží, všechna videa dál T).
Zapsat do `thumbnail/PUVOD.md` řádkem `Varianta pokusu: T (mimo pokus — pokus S/T neběží, všechna videa dál T)`.
Dva koncepty, vybírá uživatel:

**T1 — můra kolem žárovky.** Nadpis `MOTHS`, otázka `WHY THE LIGHT?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black night background, slightly textured, no scenery. In the
centre, one single subject: a bare glowing light bulb hanging from above,
warm and bright, with one large pale moth beside it, wings spread, sharply
lit by the bulb, and a faint looping light trail curving around the bulb
where the moth has been circling. Bulb and moth together fill roughly the
middle third of the frame. Nothing else in the shot — no lamp post, no
house, no other insects, no logos.

Top of frame: the word MOTHS in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHY THE LIGHT? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — totéž, otázka na past.** Nadpis `MOTHS`, otázka `WHY CAN'T THEY LEAVE?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black night background, slightly textured, no scenery. In the
centre, one single subject: a bare glowing light bulb hanging from above,
warm and bright, with one large pale moth beside it, wings spread, sharply
lit by the bulb, and a faint looping light trail curving around the bulb
where the moth has been circling. Bulb and moth together fill roughly the
middle third of the frame. Nothing else in the shot — no lamp post, no
house, no other insects, no logos.

Top of frame: the word MOTHS in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHY CAN'T THEY LEAVE? in bold yellow
distressed grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Hlídat: smyčka dráhy **kolem** žárovky, ne spirála do ní (spirálu video vyvrací, S19), a můra
> **neletí na žárovku** (to je „přitažlivost“, kterou video popírá). Ani jeden koncept neprozrazuje
> odpověď (záda ke světlu). T1 je kratší otázka a čte se líp ve 150 px; T2 nese past, ale je delší.
> Po dodání: `-strip`, 1280×720, `thumb_check.py`, `thumbnail/PUVOD.md`, pak `thumbnails.set` (50).

### A/B test ve Studiu (připraveno 2026-12-24, zakládá uživatel ručně)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | Why Do Moths Fly Around Lights? | `render/thumbnail.jpg` |
| B | What Are Moths Really Doing Around Your Lamp? | `render/thumbnail-b.jpg` (`MOTHS` / `LOVE THE LIGHT?`) |

Titul B: opora S04–S05; návrh agenta. Stav: **nastaven uživatelem 2026-12-24, den po vydání**; dokud běží, na titul ani náhled přes API nesahat. Než se přes API sáhne na titul, popis, lokalizace nebo náhled,
přečti si `docs/thumbnail-styl.md`, „A/B test ve Studiu: jak ho založit“.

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
| **byla použita AI** | **ne.** 66 ze 73 scén je kresleno kódem (21 animací); 2 SDXL scény (S53, S58) jsou malované ilustrace podle kotvy stylu. Pět archivních snímků (les, pavouk, gekon, vrápenec, sýkora) upravených jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:04** (stopáž 623,9 s; S71 začíná 10:02, S73 s otázkou do komentářů 10:14). `zaver_check`
hlásí S71–S73 OK, dole je titulek — prvky **nahoru**. Dlaždice: „nejlepší pro diváka“, nebo
**202 What's Really in Empty Space?** (světlo, nejnovější).

---

## 6. Tagy

```
why do moths fly around lights, moths, moths and light, insects, light pollution,
dorsal light response, insect flight, streetlights, LED streetlights, artificial light at night,
bridge spider, house gecko, invasive species, pipistrelle, lesser horseshoe bat,
pollinators, caterpillars, small ermine moth, dark sky, biology explained,
science explained, there's more to it
```

---

## 7. Playlist

Návrh: **`zeme`** (*Planet Earth — What We're Doing to It*, 3 videa: mikroplasty) — video končí
světelným znečištěním a tím, co s ním dělat. Alternativa **`bezne`** (*Ordinary Things, Awkward
Questions*), protože titul je otázka na běžnou věc. Rozhoduje uživatel, pak zapsat do `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S73)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Which light near you would you switch off first? And which one could you never do without?
```
