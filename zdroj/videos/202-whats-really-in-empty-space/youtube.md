# YouTube — 202 „What's Really in Empty Space?“

Stav: **nahráno 2026-12-13** (`aFduyzV5wYA`): MP4 ručně, přes API metadata, náhled T2, lokalizace 13 jazyků, 15 titulkových stop, ASR smazán. Playlist čeká na potvrzení.
`script.md` (= `script 0.4.md`), 56 scén, 553,8 s (9:14).

| | |
|---|---|
| ID videa | `aFduyzV5wYA` |
| master | `render/final-en-202.mp4` (herní PC, 1920×1080, 9:14, dekódování bez chyb) |
| náhled | `render/thumbnail.jpg` — **T2** (prázdná skleněná krabice), varianta **T, mimo pokus**; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`, speed 0,9681), ručně ve Studiu |
| závěrečná obrazovka | S55–S56 (od 8:50), prvky **nahoru** (`zaver_check` OK) |
| karty | S22 → 166, S28 → 001, S45 → 127 (`nahraj.py` je vypíše) |
| playlist | **`fyzika`** (návrh, potvrdí uživatel) |
| komentář kanálu | otázka ze S56, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, karty, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace (`diagrams/gen/animace.py`).

```bash
V=videos/202-whats-really-in-empty-space
python tools/odkaz_web.py --repo --jen 202                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=aFduyzV5wYA --bez-titulku  # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 202                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
What's Really in Empty Space?
```

> Wh-otázka, 29 znaků, potvrdil uživatel 2026-12-13. Je to doslova ústřední otázka videa (S05)
> a zazní znovu v S54, kde video odpovídá. Odpověď přichází po vrstvách (světlo stěn → reliktní
> záření → neutrina a temná hmota → pole → temná energie), takže ji titul neprozradí.

---

## 2. Popis

```
Take a box and pump everything out of it, down to the last molecule of air. Even some of the emptiest space on Earth, inside a small trap at CERN that kept antimatter for more than a year, still isn't empty. So what's really in empty space? And why does some of it seem to be pushing the universe apart?

This video takes the box apart layer by layer: the light its own walls give off, the leftover glow of the early universe, and the ancient neutrinos and dark matter that pass straight through any wall. Then the fields underneath it all, the 1947 measurement that first showed they're never quite still, light bouncing off light at CERN, and dark energy, which may be the energy of empty space itself, along with the puzzle of why it's so small.

Sources: S. Sellner et al., New Journal of Physics (2017); BASE collaboration, CERN; Particle Data Group, Review of Particle Physics (2024); K. M. Ferrière, Reviews of Modern Physics (2001); W. E. Lamb and R. C. Retherford, Physical Review (1947); H. A. Bethe, Physical Review (1947); ATLAS Collaboration, Physical Review Letters (2019); A. G. Riess et al., Astronomical Journal (1998); S. Perlmutter et al., Astrophysical Journal (1999); Planck Collaboration (2018); J. Martin, Comptes Rendus Physique (2012); M. P. Hobson, G. Efstathiou and A. N. Lasenby, General Relativity (2006); Lee et al., Astrophysical Journal (2026).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/whats-really-in-empty-space/

CHAPTERS
00:00 Emptying a box
00:42 Can space be truly empty?
01:02 One of the emptiest places on Earth
01:50 The walls are glowing
02:33 The glow of the early universe
03:09 Neutrinos that ignore walls
03:38 Dark matter
03:58 What's left when everything is gone
04:13 Fields that never sit still
04:59 1947: a tiny gap in hydrogen
05:42 Light bouncing off light
06:16 Does empty space weigh anything?
06:57 How much dark energy is there?
07:40 The worst prediction in physics?
08:34 So what's really in empty space?

IMAGE CREDITS
Experimental area at CERN's Antiproton Decelerator (AD) Hall — Mikkel D. Lund, CC BY-SA 3.0
Cosmic Microwave Background (CMB) — ESA and the Planck Collaboration, CC BY 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky podle `sources.json`: S08 (Lund, CC BY-SA 3.0)
> a S18 (ESA/Planck, CC BY 4.0). S06 (Aristotelés), S33 (Lamb, Nobel foundation) a S42 (SN 1994D,
> NASA/ESA) jsou public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 202`, ručně se nepíše.
>
> Kapitoly ze scén S01, S06, S08, S13, S18, S21, S24, S26, S28, S33, S37, S41, S45, S49, S54
> (`work/timing.json`, začátky scén, zaokrouhleno dolů). 15 kapitol, první na 00:00, nejkratší
> 15 s (S26 → S28), poslední 39 s do konce.
>
> Popis drží výhrady scénáře: „some of the emptiest space on Earth“ jako v S08 — určitý člen
> („the emptiest“) by tvrdil rekord, který fact check nedoložil. Temná energie „may be“ (S44
> „simplest explanation“). Zdroje podle `factcheck.md`; Hobson a Ferrière čteny jen sekundárně,
> uvedené jako zdroj tvrzení; Riess a Perlmutter přes `research.md` §5.

---

## 3. Náhled

**Varianta T, mimo pokus** (rozhodnutí o S/T je odložené). Zapsat do `thumbnail/PUVOD.md` řádkem
`Varianta pokusu: T (mimo pokus, rozhodnutí o S/T odloženo)`. Dva koncepty, vybírá uživatel:

**T1 — prázdný skleněný zvon.** Nadpis `EMPTY SPACE`, otázka `WHAT'S INSIDE?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: a clear glass laboratory bell
jar standing on a round metal vacuum-pump plate, completely empty inside,
sharply lit, high-key, glossy highlights on the glass, filling roughly
the middle third of the frame. Nothing else in the shot — no objects
inside the jar, no hands, no people, no logos, no brand.

Top of frame: the words EMPTY SPACE in bold white distressed grunge
capitals, very large, spanning about 80% of the width.

Bottom of frame: the question WHAT'S INSIDE? in bold yellow distressed
grunge capitals, large, spanning about 60% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — prázdná krabice.** Nadpis `NOTHING`, otázka `OR IS IT?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: an open, completely empty
clear glass cube box with thin metal edges, seen slightly from above so
the empty inside is visible, sharply lit, high-key, glossy, filling
roughly the middle third of the frame. Nothing else in the shot — nothing
inside the box, no hands, no people, no logos, no brand.

Top of frame: the word NOTHING in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question OR IS IT? in bold yellow distressed grunge
capitals, large, spanning about 50% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Ani jeden koncept neprozrazuje odpověď (světlo, neutrina, pole, temná energie) — předmět je
> v obou záměrně prázdný. T1 pojmenuje téma přímo (*empty space*) a zvon na pumpě je ve 150 px
> čitelný symbol vakua; otázka je wh. T2 navazuje na krabici, se kterou video začíná a končí
> (S01, S56), *NOTHING / OR IS IT?* je paradox, ale ano/ne otázka (u náhledu přípustné jako
> u 201, titul zůstává wh) a skleněná krychle se ve 150 px může číst jako „nic“ doslova.
> Po dodání: `-strip`, 1280×720, `thumb_check.py`, `thumbnail/PUVOD.md`, pak `thumbnails.set` (50).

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
| **byla použita AI** | **ne.** 49 z 56 scén je kresleno kódem (22 animací); 2 SDXL scény (S32 laboratoř, S41 noční kopec) jsou malované ilustrace podle kotvy stylu; 5 archivních snímků (S06, S08, S18, S33, S42) upravených jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:54** (stopáž 553,8 s; S55 začíná 8:50, S56 s otázkou do komentářů 9:00). `zaver_check`
hlásí S55 i S56 OK, dole je titulek — prvky **nahoru**. Dlaždice: **166 Why Do Neutrinos Pass
Through Everything?** (navazuje na S21–S23), nebo druhá „nejlepší pro diváka“.

### Karty

| scéna | čas | karta |
|---|---|---|
| S22 | 3:19 | 166 (neutrina) |
| S28 | 4:13 | 001 (EM vlny) |
| S45 | 6:57 | 127 (lžička neutronové hvězdy, opačný extrém hustoty) |

---

## 6. Tagy

```
what's really in empty space, vacuum, is empty space empty, quantum vacuum, cosmic microwave
background, relic neutrinos, dark matter, dark energy, cosmological constant problem, Lamb shift,
light-by-light scattering, ATLAS, CERN antiprotons, BASE experiment, Torricelli vacuum,
vacuum energy, quantum fields, science explained, there's more to it
```

---

## 7. Playlist

**`fyzika`** (*Physics That Sounds Simple Until You Ask*) — návrh, potvrdí uživatel. Alternativa
`vesmir` (temná energie, reliktní záření), ale jádro videa je fyzika vakua, ne vesmír.

---

## 8. Komentář kanálu (otázka ze S56)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
If a box can still hold light, neutrinos and restless fields, can anything ever be truly empty, or is "nothing" just an idea?
```
