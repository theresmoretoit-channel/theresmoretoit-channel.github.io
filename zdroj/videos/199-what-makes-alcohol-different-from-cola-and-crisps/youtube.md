# YouTube — 199 „What Makes Alcohol Different From Cola and Crisps?“

Stav: **nahráno 2026-12-12** (`lyS7kIcrjh0`): nastavení, popis, náhled T1, 13 lokalizací, 15 titulkových stop, playlist `telo`. Zbývá komentář po zveřejnění. `script.md` (= `script 0.8.md`), 62 scén, 578,5 s (9:38).

| | |
|---|---|
| ID videa | `lyS7kIcrjh0` |
| master | `render/final-en-199.mp4` (herní PC, 3× supersampling) |
| náhled | `render/thumbnail.jpg` — varianta **T, mimo pokus** (jako 197: rozhodnutí o S/T odloženo, 199 je liché); koncepty v bodě 3 |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex nad všemi překlady proběhl 2026-12-12) |
| americká stopa | `render/audio-en-US.m4a` (`script.en-US.md`: chips, fries), ručně ve Studiu |
| závěrečná obrazovka | S60–S61 (od 9:18), prvky **nahoru** (`zaver_check` OK) |
| karty | žádné |
| playlist | **`telo`** (potvrdil uživatel 2026-12-12), zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S61, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/199-what-makes-alcohol-different-from-cola-and-crisps
python tools/odkaz_web.py --repo --jen 199                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 199                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
What Makes Alcohol Different From Cola and Crisps?
```

> Wh-otázka, 50 znaků; je to zároveň ústřední otázka videa (S04 = S54), odpověď (dvoje hodiny:
> pomalé jako všechno na stole, rychlé jen u alkoholu) je až v S54–S55. Britské *crisps*
> zůstává i pro americkou stopu (rozhodnuto při v0.7, `notes.md`).

---

## 2. Popis

```
Friday evening. Half a litre of beer, a can of cola, a bag of crisps, a plate of chips, and a cigarette after dinner. None of it is good for you, and your body deals with all of it by morning. So what actually makes these things harmful, and what makes alcohol different from the rest?

This video follows the table through one night: what your body does with the sugar, the salt, the fat, the alcohol and the smoke, and why coping with something isn't the same as undoing it. Then a detour into history: did people in the Middle Ages really drink beer because water would kill them, why did the brewery workers on Broad Street escape the cholera of 1854, and how a tax cut on tea in 1784 may have saved lives without anyone planning it. And finally, why "the same group of carcinogens" doesn't mean "equally dangerous", and what a smoker who made it to ninety does and doesn't prove.

Sources: C. R. Markus, P. J. Rogers, Physiology & Behavior (2020); L. Sun, M. W. Empie, Nutrition & Metabolism (2012); M. A. Carrigan et al., PNAS (2015); A. Maro et al., Science Advances (2025); Ælfric's Colloquy (c. 1000, Fordham Medieval Sourcebook); F. Vriesekoop et al., Journal of the Institute of Brewing (2012); A. Çobo et al., Journal of Food Protection (2023); J. Snow, On the Mode of Communication of Cholera (1855); F. M. Antman, Review of Economics and Statistics (2023); F. Imamura et al., BMJ (2015); WHO, Global status report on alcohol and health and treatment of substance use disorders (2024); R. Doll et al., BMJ (1994, 2004); IARC Monographs, Questions and Answers.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-makes-alcohol-different-from-cola-and-crisps/

CHAPTERS
00:00 Friday evening
00:36 The cola
01:10 Crisps, chips and beer
01:48 The cigarette
02:12 How the body copes
02:31 Ten million years of practice
03:23 Beer instead of water?
04:21 Broad Street, 1854
05:10 The drink that really saved lives
05:57 Where the harm comes from
06:40 The fast side
07:16 The cigarette, slow and steep
07:45 Same group, not the same danger
08:34 So what makes alcohol different?

IMAGE CREDITS
Young chimpanzee eating — Warren Garst, CC BY-SA 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
John Snow's cholera map (1854) and George Morland's The Tea Garden are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky podle `sources.json`: jen S18 (CC BY-SA 4.0).
> S28 (Snowova mapa, výřez v `art/snow-mapa.png`) a S36 (Morland, Tate) jsou public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 199`, ručně se nepíše.
>
> Kapitoly ze scén S01, S05, S08, S12, S14, S16, S22, S28, S35, S40, S45, S49, S50, S54
> (`work/timing.json`, začátky scén včetně `lead_in`, zaokrouhleno dolů). 14 kapitol, první
> na 00:00, nejkratší 19 s (S14 → S16), poslední 64 s do konce.
>
> **Popis neprozrazuje odpověď** (dvoje hodiny): ptá se, a čaj má „may have“ jako short 03
> (Antman neuvádí absolutní počet). Zdroje podle `factcheck.md` a `research.md`. Britský
> pravopis jako hlas.

---

## 3. Náhled

**Varianta T, mimo pokus** (stejně jako 197: rozhodnutí o S/T je odložené, 199 je liché).
Zapsat do `thumbnail/PUVOD.md` řádkem `Varianta pokusu: T (mimo pokus, rozhodnutí o S/T odloženo; 199 je liché)`.
Dva koncepty, vybírá uživatel:

**T1 — sklenice piva.** Nadpis `ALCOHOL`, otázka `WORSE THAN COLA?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: a tall glass of golden lager
with a thick white head of foam, condensation droplets on the glass,
sharply lit, high-key, glossy, filling roughly the middle third of the
frame. Nothing else in the shot — no bottle, no can, no props, no hands,
no logos, no brand.

Top of frame: the word ALCOHOL in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WORSE THAN COLA? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — pivo a cola vedle sebe.** Nadpis `ALCOHOL`, otázka `WHAT'S THE DIFFERENCE?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, side by side as one compact group: a glass of
golden lager with white foam and a plain red unbranded soda can, the
same height, the same lighting, sharply lit, high-key, glossy, together
filling roughly the middle third of the frame. Nothing else in the shot —
no crisps, no food, no hands, no logos, no brand names, no text on the can.

Top of frame: the word ALCOHOL in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHAT'S THE DIFFERENCE? in bold yellow
distressed grunge capitals, large, spanning about 73% of the width.

High contrast, bright subjects against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Hlídat: plechovka **bez značky** (žádné logo Coca-Coly ani podobné písmo), jinak náhled
> imituje skutečnou značku. Ani jeden koncept neprozrazuje odpověď (dvoje hodiny, opilost).
> T1 je jeden předmět (princip 1), T2 nese paradox obrazem, ale jsou to dva předměty.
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
| **byla použita AI** | **ne.** 57 z 62 scén je kresleno kódem (23 animací); S28 nese výřez Snowovy mapy (public domain) překreslený do palety; 3 SDXL scény (S15, S22, S58) jsou malované ilustrace podle kotvy stylu. Dva archivní snímky (šimpanz, Morlandův obraz) upravené jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:18** (stopáž 578,5 s; S60 začíná 9:16, S61 s otázkou do komentářů 9:25). `zaver_check`
hlásí S60 i S61 OK, dole je titulek — prvky **nahoru**. Dlaždice: **194 Why Do We Drink to
Good Health?** a **175 What Does Your Body Actually Do With Alcohol?** (série o alkoholu),
nebo druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
what makes alcohol different, alcohol, alcohol vs sugar, cola, crisps, chips, smoking,
homeostasis, liver, blood sugar, carbon monoxide, drunken monkey hypothesis,
medieval beer myth, John Snow, Broad Street pump, cholera 1854, tea tax 1784,
IARC group 1, processed meat, survivorship bias, health risk, science explained,
there's more to it
```

---

## 7. Playlist

**`telo`** (*Your Body, and How Long It Lasts*), na konec; potvrdil uživatel 2026-12-12
(175 a 194 tam jsou, 194 navíc v `lide`).

---

## 8. Komentář kanálu (otázka ze S61)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Which everyday habit do people judge too harshly? And which one do we let off too easily?
```
