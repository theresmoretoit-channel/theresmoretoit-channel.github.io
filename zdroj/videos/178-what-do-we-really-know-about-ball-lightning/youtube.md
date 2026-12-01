# YouTube — 178 „What Do We Really Know About Ball Lightning?“

Stav: **připraveno k nahrání.** Draft 2 schválený uživatelem 2026-11-30,
`script 0.4.md` = `script.md`, 52 scén, 8:29.

| | |
|---|---|
| ID videa | `sBpxCZUymNs` — https://youtu.be/sBpxCZUymNs (nahráno 2026-12-01: metadata, náhled, 13 lokalizací, 15 stop titulků) |
| master | `render/final-en-178.mp4` (herní PC, 508,9 s, 1920×1080, −14,0 LUFS, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — C1 `BALL LIGHTNING` / `IS IT REAL?`, původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S50–S51 (od 08:09), **horní polovina** (níž) |
| karty | žádné |
| playlist | **`fyzika`** za 177 (zařazeno 2026-12-01) |
| komentář kanálu | otázka ze S51, v `pripnute-komentare.md`; vloží timer po zveřejnění |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/178-what-do-we-really-know-about-ball-lightning
python tools/nahraj.py $V --k-videu=sBpxCZUymNs --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 178                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-178-what-do-we-really-know-about-ball-lightning'
```

---

## 1. Titul

```
What Do We Really Know About Ball Lightning?
```

---

## 2. Popis

```
On a Sunday afternoon in October 1638, during a violent storm, a great ball of fire came in through a window of a crowded church on Dartmoor. At least four people died. People have reported glowing balls like this for centuries: they appear in a storm, float through the air and vanish after a few seconds. And for a long time, many scientists doubted ball lightning existed at all.

This video separates what people believe from what has been counted, measured or made in a lab. A survey of almost 16,000 employees at Oak Ridge, and what the witnesses agree on. The death of Georg Richmann in 1753, the most famous case, and why it is weaker evidence than it looks. Glowing balls made with microwaves and with an electric arc on silicon. A ball of light that researchers in China caught by accident in 2012, while they were studying ordinary lightning. And the reports that don't fit any of it: a ball floating down the aisle of an airliner, Pyotr Kapitsa's radio-wave idea, and the suggestion that some balls exist only in the witness's head.

Sources: A True Relation of those Sad and Lamentable Accidents… (London, 1638); McNally, Preliminary Report on Ball Lightning, Oak Ridge National Laboratory (1966); Rakov & Uman, Lightning: Physics and Effects (2003); Keul, History of Geo- and Space Sciences (2021); Watson, Philosophical Transactions of the Royal Society (1754); An Account of the Death of Mr. George William Richman, Philosophical Transactions (1755); Abrahamson & Dinniss, Nature (2000); Dikhtyar & Jerby, Physical Review Letters (2006); Paiva et al., Physical Review Letters (2007); Cen, Yuan & Xue, Observation of the Optical and Spectral Characteristics of Ball Lightning, Physical Review Letters (2014); Jennison, Ball Lightning, Nature (1969); Kapitsa, Doklady Akademii Nauk SSSR (1955); Peer & Kendl, Transcranial stimulability of phosphenes by long lightning electromagnetic pulses, Physics Letters A (2010), and its erratum.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-do-we-really-know-about-ball-lightning/

CHAPTERS
00:00 A ball of fire in a church
00:45 What the witnesses agree on
02:05 The most famous victim
03:02 Why it's so hard to measure
03:29 An idea: burning soil
03:47 Ball lightning in the lab
04:36 Caught by accident
05:29 Where there's no soil
05:52 Radio waves from the storm
06:25 Only in your head?
07:49 So what do we really know?

IMAGE CREDITS
The Great Storm at Widecombe, 17th-century woodcut — public domain
Georg Wilhelm Richmann, engraving — public domain
The death of Richmann, 1753 — public domain
Mikhail Lomonosov (1757) — Christian Albert Wortmann, Étienne Fessard, public domain
Ball lightning, illustration — public domain
Pyotr Kapitsa, 1964 — Piotr Barącz, public domain
via Wikimedia Commons
```

> **Blok se kopíruje CELÝ.** Všech šest archivních snímků (S10, S14, S15, S17b, S36, S38) je
> volné dílo, atribuce není povinná, uvedená je ze slušnosti. V `sources.json` žádné `CC BY*`.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 178` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S06, S14, S19, S23, S25, S29, S35, S38, S41, S48 (`work/timing.json`,
> zaokrouhleno dolů), je jich 11, první na 00:00, nejkratší 18 s (S23 → S25). Zdroje
> z `factcheck.md`, sekce „Zdroje“ všech tří částí, jen primární. Popis neprozrazuje závěr
> S48–S50 (že aspoň některé jsou skutečné, ale nevíme, jestli jde o jeden jev, a nikdo je
> nevyrobil celé) — vyjmenuje cesty, kterými video jde, ne kam dojde. Čínské spektrum z roku
> 2012 v popisu je, stejně jako u 177; je to nejsilnější háček tématu.

---

## 3. Náhled

**Vybráno C1** (2026-12-01): `render/thumbnail.jpg`, oranžová koule s výboji nad tmavou planinou,
`BALL LIGHTNING` / `IS IT REAL?`. Původ, otisk a proč ne druhá varianta: `thumbnail/PUVOD.md`.
Koncepty v `thumbnail/PROMPT.md`. Nesmí
prozradit odpověď — ani to, že je kulový blesk skutečný, ani že ho nikdo neumí vyrobit celý.
Musí se odlišit od 177 (`LIGHTNING` / `HOW DOES IT START?`, blesk z mraku) a 176 (letadlo).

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
| **byla použita AI** | **ne**. 45 z 52 scén je kreslených kódem, 6 archivních snímků upravených jen barevně (S10 dřevoryt bouře ve Widecombe, S14 Richmann, S15 Richmannova smrt, S17b Lomonosov, S36 ilustrace kulového blesku, S38 Kapica). Jediná scéna ze SDXL (S29) je malovaná ilustrace bouřky nad planinou, ne skutečné místo ani událost — doprovází čínské pozorování, ale plošinu ani přístroje nezobrazuje. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **08:09** (stopáž 508,9 s; S50 začíná 08:06, S51 08:13). `zaver_check` hlásí S50–S51 OK,
spodní rohy jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh
**177 *How Does Lightning Actually Work?*** (177 končí kulovým bleskem a čínským spektrem, 178 je
jeho rozvedení), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
ball lightning, what is ball lightning, is ball lightning real, ball lightning explained,
ball lightning spectrum, ball lightning in the lab, Georg Richmann, Great Thunderstorm 1638,
Widecombe, Kapitsa, phosphenes, lightning, thunderstorm, atmospheric electricity, unexplained
phenomena, science explained, physics explained, there's more to it
```

---

## 7. Playlist

**`fyzika`** hned za 177 (pokračování jeho závěru o kulovém blesku). Zařazeno 2026-12-01.

---

## 8. Komentář kanálu (otázka ze S51)

Už je v `pripnute-komentare.md`:

```
Which explanation of ball lightning do you find most convincing: burning soil, radio waves, a trick of the eye, or something nobody has thought of yet?
```
