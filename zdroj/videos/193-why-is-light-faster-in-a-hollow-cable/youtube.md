# YouTube — 193 „Why Is Light Faster in a Hollow Cable?“

Stav: **nahráno** (`XfTW8GPAt1o`), náhled nahrán. Master `render/final-en-193.mp4` hotový (2026-12-07, 592,32 s = 9:52, −14,1 LUFS).
`script.md` (= `script 0.5.md`), 70 scén. Shorty 01–03 zvlášť (`shorts/193-…/`).

| | |
|---|---|
| ID videa | `XfTW8GPAt1o` |
| master | `render/final-en-193.mp4` (592,32 s, 9:52) |
| náhled | `render/thumbnail.jpg` — klasika **T** (pokus S/T odložen na 195), nahrán 2026-12-07 |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — **až po Codexu nad všemi překlady** |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S69–S70 (od 9:32), prvky **nahoru** (dole je titulek) |
| karty | žádné |
| playlist | **`fyzika`**, zapsáno a vloženo 2026-12-07 |
| komentář kanálu | otázka ze S70, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/193-why-is-light-faster-in-a-hollow-cable
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 193                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Is Light Faster in a Hollow Cable?
```

> Wh-otázka, 38 znaků. Odpověď titul neprozrazuje.

---

## 2. Popis

```
Almost every message you send spends most of its journey inside a thread of glass, and in glass, light travels at only two thirds of its speed in a vacuum. Now engineers have built a cable with nothing in the middle but air, and light runs through it at more than 99 per cent of its top speed. So why is light faster in a hollow cable?

This video looks at the two popular explanations for why glass slows light down, and why neither is how physicists actually work it out. Then: how do you keep light inside a tube of air, when the glass is the very thing that normally holds it in? What does a soap bubble have to do with it, why did a fibre full of air end up losing less light than the best glass ever made, and who is willing to pay for a few milliseconds?

Sources: I. H. Malitson, JOSA (1965); R. F. Cregan et al., Science (1999); P. St. J. Russell, Science (2003); F. Poletti, Optics Express (2014); Petrovich et al., Nature Photonics (2025); Hong et al., Microsoft, ECOC (2025); M. Mansuripur, Optics & Photonics News (1998); V. Cooray et al., arXiv (2024); Corning SMF-28e+ product information (2014); Nobel Foundation, Physics 2009; IEEE Milestone, first low-loss optical fibre (1970); Microsoft, acquisition of Lumenisity (2022); Azure Networking Blog (2025); The Register (2013).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-is-light-faster-in-a-hollow-cable/

CHAPTERS
00:00 Light is slow in glass
00:51 Two popular pictures
01:40 What really happens in glass
03:47 Take the glass out
04:29 A mirror made of holes
05:19 Less glass, not more
05:43 The soap-bubble trick
06:41 The second surprise
07:25 Back to 1966
08:33 What a few milliseconds buy

IMAGE CREDITS
Charles K. Kao — David Dobkin, CC BY-SA 3.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/3.0
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímek je jediný: S56 (portrét Charlese Kaa, David Dobkin,
> CC BY-SA 3.0). Jiné archivní snímky video nemá (1 SDXL ilustrace S68, zbytek kresba kódem),
> proto chybí věta o public domain.
>
> **Řádek s odkazem na web** doplnil `tools/odkaz_web.py`, ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S13, S27, S33, S39, S42, S48, S54, S63 (`work/timing.json`, začátky
> scén včetně `lead_in` 0,15 s, zaokrouhleno dolů). 10 kapitol, první na 00:00, nejkratší 24 s
> (S39 → S42), poslední 79 s do konce.
>
> **Popis neprozrazuje odpověď** (sčítání vln, ne čekání; antirezonance tenkých stěn; trasa
> rozhoduje víc než rychlost): jen pokládá otázky. Zdroje podle `factcheck.md` (primární; Spread
> Networks jen přes The Register, Wikipedie se neuvádí). Britský pravopis jako hlas.

---

## 3. Náhled

**Nahrána klasika T** (`thumbnail/t-tmava-koncept.png` → `render/thumbnail.jpg`): tmavé pozadí,
prázdná skleněná trubka s bílým paprskem, `LIGHT` / `FASTER WHEN EMPTY?`. Světlá S byla na YouTube
jen pár minut; pokus S/T odložen na 195. Postup a důvody v `thumbnail/PUVOD.md`.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex proběhl nad všemi 13 překlady a nálezy jsou zapracované (2026-12-07).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 68 ze 70 scén je kresleno kódem (25 animací); 1 SDXL (S68, datacentrum) je malovaná ilustrace podle kotvy stylu, `photograph` v negativu (bez stylu vycházela fotorealisticky). Jediný archivní snímek (S56 Kao) upravený jen barevně a vsazený do rámu. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:32** (stopáž 592,3 s; S69 začíná 9:28, S70 s otázkou do komentářů 9:37). `zaver_check`
hlásí S69 i S70 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh nejbližší fyzikální
video z playlistu `fyzika`, druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
hollow core fibre, hollow-core fiber, optical fibre, fiber optics, speed of light, refractive index,
why does light slow down in glass, Ewald-Oseen, antiresonant fibre, photonic bandgap fibre,
Francesco Poletti, University of Southampton, Charles Kao, Microsoft Lumenisity, low latency,
high-frequency trading, internet cables, physics explained, there's more to it
```

---

## 7. Playlist

Návrh **`fyzika`**, na konec. **Do `playlisty.json` zatím nezapsáno** — potvrdí uživatel.

---

## 8. Komentář kanálu (otázka ze S70)

Zapsáno do `pripnute-komentare.md` a vloženo 2026-12-08 (`lc=UgxRqBLkqJZ1p2FdLD54AaABAg`), připnout ručně:

```
Most long-distance internet traffic still travels through glass, at about two thirds of light speed. Where do you think that missing third matters most?
```
