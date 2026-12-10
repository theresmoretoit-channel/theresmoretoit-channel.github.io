# YouTube — 197 „What Would It Take to Run Time Backwards?“

Stav: **nahráno** (`96xWjhZJlmU`, 2026-12-10, zatím soukromé): nastavení, popis, tagy, lokalizace 13 jazyků
a titulky 15 stop, náhled T (přesýpací hodiny). `script.md` (= `script 0.5.md`), 65 scén, 570,1 s (9:30).

| | |
|---|---|
| ID videa | `96xWjhZJlmU` |
| master | `render/final-en-197.mp4` |
| náhled | `render/thumbnail.jpg` — **T** (tmavá; uživatel 2026-12-10: na pokus S/T zatím nebyl čas), nahrán 2026-12-10 |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — **až po Codexu nad všemi překlady** |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S70–S71 (od 9:10), prvky **nahoru** (dole je titulek) |
| karty | S07 (0:47) → `008-what-is-time-actually` („In an earlier video…“) |
| playlist | **`fyzika`**, vloženo 2026-12-10 (pozice 19) |
| komentář kanálu | otázka ze S71, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, karta u S07, americká audiostopa, osvědčení
o zproštění (pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/197-why-does-time-only-move-forward
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 197                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
What Would It Take to Run Time Backwards?
```

> Wh-otázka, 41 znaků. Rozhodnuto 2026-12-08 (`notes.md`): *Why Does Time Only Move Forward?*
> slibuje odpověď, kterou už dalo 008; ta hledaná fráze je proto v první větě popisu a v tazích.

---

## 2. Popis

```
A drop of blue dye, smeared through a jar of syrup into a faint haze. Turn the jar's inner cylinder back, and the drop comes back. It is a real demonstration, first described in 1960, and the laws of physics work just as well in reverse. So why does time only move forward, and what would it actually take to run it backwards?

This video follows the people who tried. Loschmidt's objection to Boltzmann, Borel's calculation of just how perfect a reversal would have to be, Hahn's spin echo, the MIT experiment that reversed the forces between nuclei, a photon rewound in Vienna, and a 2026 proposal for a box of atoms in which time runs backwards. How far back can any of them go, and what stops them? And is there anywhere the laws of physics themselves can tell forwards from backwards?

Sources: J. P. Heller, Am. J. Phys. (1960); Stanford Encyclopedia of Philosophy, Boltzmann's Work in Statistical Physics; É. Borel, J. Phys. (1913) and Introduction géométrique à quelques théories physiques (1914); E. L. Hahn, Phys. Rev. (1950); W.-K. Rhim, A. Pines, J. S. Waugh, Phys. Rev. Lett. (1970) and Phys. Rev. B (1971); P. Schiansky et al., Optica (2023); Y. Aharonov, A. C. Elitzur, arXiv:2611.12971 (2026); J. H. Christenson, J. W. Cronin, V. L. Fitch, R. Turlay, Phys. Rev. Lett. (1964); CPLEAR Collaboration, Phys. Lett. B (1998); BaBar Collaboration, Phys. Rev. Lett. (2012); J. Orban, A. Bellemans, Phys. Lett. A (1967); D. Levesque, L. Verlet, J. Stat. Phys. (1993).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-does-time-only-move-forward/

CHAPTERS
00:00 A drop that comes back
01:08 Loschmidt's objection
01:58 How perfect would it have to be?
02:27 Hahn's spin echo
03:53 Reversing the forces themselves
04:24 What can be undone
04:53 Rewinding a photon
05:19 A box where time runs backwards
06:29 Where the rewind stops
07:22 Do the laws care which way time runs?
08:38 What it would take

IMAGE CREDITS
MRI-Philips — Jan Ainali, CC BY 3.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by/3.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímek je jediný: S29 (MRI-Philips, Jan Ainali, CC BY 3.0).
> Boltzmann (S10), Loschmidt (S11) a Borel (S16) jsou public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 197`, ručně se nepíše.
>
> Kapitoly ze scén S01, S10, S16, S20, S31, S35, S40, S43, S51, S56, S65 (`work/timing.json`,
> začátky scén včetně `lead_in` 0,15 s, zaokrouhleno dolů). 11 kapitol, první na 00:00, nejkratší
> 26 s (S40 → S43), poslední 52 s do konce.
>
> **Popis neprozrazuje odpověď** (hranice je v informaci, kterou nejde sledovat, ne v zákonech;
> kaony šipku nevysvětlují): jen pokládá otázky. Zdroje podle `factcheck.md` (primární; Boltzmann
> 1872 a Loschmidt 1876 přes SEP, jak je ověřoval fact check). Sabinino video se v popisu
> nejmenuje. Britský pravopis jako hlas.

---

## 3. Náhled

**Nahráno 2026-12-10** (`thumbnail/t-presypaci-hodiny.png` → `render/thumbnail.jpg`), původ v `thumbnail/PUVOD.md`.

**Varianta T** (tmavá šablona). 197 je liché a podle pokusu by mělo dostat S, ale uživatel 2026-12-10
na rozhodnutí o pokusu neměl čas, proto zatím T; zapsat do `thumbnail/PUVOD.md` jako
`Varianta pokusu: T (mimo pokus, rozhodnutí odloženo)`. Námět: přesýpací hodiny, písek teče nahoru.

Zadání do obrázkového nástroje:

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: a classic glass hourglass with
a dark wooden frame, standing upright, with its golden sand flowing
UPWARDS: a thin stream rises from the pile in the lower bulb through the
narrow neck, and the sand collects against the top of the upper bulb.
It must be unmistakable that the sand defies gravity. Sharply lit,
high-key, glossy, filling roughly the middle third of the frame.
Nothing else in the shot — no props, no clocks, no hands, no logos.

Top of frame: the word TIME in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question RUN IT BACKWARDS? in bold yellow
distressed grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Hlídat: písek musí ve 150 px viditelně stoupat (nástroje rády nakreslí obyčejně padající písek)
> a nástroj nesmí přepsat text. Obraz neprozrazuje odpověď (informace, ne zákony), jen paradox.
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
| **byla použita AI** | **ne.** 59 z 65 scén je kresleno kódem (20 animací); 2 SDXL scény jsou malované ilustrace podle kotvy stylu. Čtyři archivní snímky (Boltzmann, Loschmidt, Borel, MRI) upravené jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:10** (stopáž 570,1 s; S70 začíná 9:12, S71 s otázkou do komentářů 9:19). `zaver_check`
hlásí S70 i S71 OK, dole je titulek — prvky **nahoru**. Dlaždice: **008 What Is Time, Actually?**
(rozhodnuto v `notes.md`: video na něj navazuje), druhá „nejlepší pro diváka“.

### Karta

S07 („In an earlier video, we looked at why a dropped egg breaks…“) začíná **0:47** →
karta na **008 What Is Time, Actually?**

---

## 6. Tagy

```
why does time only move forward, can time run backwards, arrow of time, time reversal, reversing time,
Loschmidt paradox, Boltzmann, entropy, spin echo, Erwin Hahn, magic echo, unmixing experiment,
quantum time reversal, Aharonov Elitzur, kaons, CP violation, T violation, CPLEAR, physics explained,
there's more to it
```

---

## 7. Playlist

**`fyzika`** (je tam i 008), na konec; potvrdil uživatel, vloženo 2026-12-10.

---

## 8. Komentář kanálu (otázka ze S71)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Is the arrow of time a law of nature, or just a limit on what we can keep track of?
```
