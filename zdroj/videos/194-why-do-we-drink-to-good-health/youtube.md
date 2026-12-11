# YouTube — 194 „Why Do We Drink to Good Health with Something That Causes Cancer?“

Stav: **nahráno** (`bwpAM21RuA8`) 2026-12-10: nastavení, náhled, 13 lokalizací, 15 titulkových stop, playlisty `telo` + `lide`. `script.md` (= `script 0.6.md`), 71 scén,
`work/timing.json` 578,69 s.

| | |
|---|---|
| ID videa | `bwpAM21RuA8` |
| master | `render/final-en-194.mp4` (578,70 s, 9:39, −14,0 LUFS, herní PC 2026-12-10) |
| náhled | `render/thumbnail.jpg` — klasika **T** `CHEERS` / `TO YOUR HEALTH?` (`thumbnail/PUVOD.md`); 194 je před pokusem S/T |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — **až po Codexu nad všemi překlady** |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S69–S71 (od 9:16), dlaždice 175; **a u 175 nastavit dlaždici 194** |
| karty | S52 (~6:33, *„in our video about what your body does with alcohol“*) → 175 |
| playlist | **`telo`** (Your Body, and How Long It Lasts) a **`lide`** (Why We Do What We Do), vloženo 2026-12-10 |
| komentář kanálu | otázka ze S71, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, karta na 175, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/194-why-do-we-drink-to-good-health
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 194                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Do We Drink to Good Health with Something That Causes Cancer?
```

> Wh-otázka, 65 znaků. Paradox je v titulu, odpověď (zvyk, přání, ne lékařské tvrzení) ne.

---

## 2. Popis

```
In much of Europe, the word you say when you raise a glass means health. And the drink in that glass is classified as carcinogenic to humans, in the same group as tobacco smoke. That sounds like a modern irony, but people have been noticing the problem for twenty-four centuries. So why do we still drink to good health?

This video follows the wish from a Greek comedy about ten bowls of wine, through an Old English greeting and a legendary golden cup, to the distillers who called their strongest product the water of life. Then: what happened when an English lawyer called toasting a sickness, and when Puritan Massachusetts made it illegal? What does Group 1 actually mean, what became of the glass a day that was supposed to be good for your heart, and why is Ireland's cancer warning still not on the bottle?

Sources: Eubulus, quoted in Athenaeus, Deipnosophists 2.36; Homer, Iliad 9; Geoffrey of Monmouth, History of the Kings of Britain (c. 1136); W. Prynne, Healthes: Sicknesse (1628); Records of the Governor and Company of the Massachusetts Bay, vol. 1 (1639) and vol. 2 (1645); Winthrop's Journal, ed. J. K. Hosmer (1908); D. Gentilcore, Social History of Medicine (2020); IARC Monographs, Agents Classified and List of Classifications by Cancer Sites; IARC Handbooks of Cancer Prevention, vol. 20A (2023); WHO, news release of 25 June 2024; A. G. Shaper et al., The Lancet (1988); J. Zhao et al., JAMA Network Open (2023); GBD 2020 Alcohol Collaborators, The Lancet (2022); Ireland, S.I. No. 249/2023 and S.I. No. 423/2025.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-do-we-drink-to-good-health/

CHAPTERS
00:00 A toast to health
00:23 Ten bowls of wine
01:34 A greeting, not a drink
02:41 The water of life
03:43 Healths: Sickness
04:35 Massachusetts bans the toast
06:04 What we can measure now
07:31 A glass a day
08:22 The warning that was delayed
08:50 Such power hath custom

IMAGE CREDITS
Antiphon Painter, kylix with a symposium scene — Zde, CC BY-SA 4.0
Attic red-figure bell krater, around 390 BC — Yair-haklai, CC BY-SA 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky jsou dva: S04 (kylix, Zde) a S05 (kratér, Yair-haklai),
> oba CC BY-SA 4.0. Zbylých šest archivních (S14, S16, S17, S23, S29, S40) je public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 194`, ručně se nepíše.
>
> Kapitoly ze scén S01, S04, S13, S22, S29, S36, S48, S58, S63, S66 (`work/timing.json`, začátky
> scén včetně `lead_in` 0,15 s, zaokrouhleno dolů). 10 kapitol, první na 00:00, nejkratší 23 s
> (S01 → S04), poslední ~49 s do konce.
>
> **Popis neprozrazuje odpověď** (přání a zvyk, ne lékařské tvrzení; *Such power hath custom*
> je jen název kapitoly, bez výkladu). Zdroje podle `factcheck.md`, primární; Wikipedie
> a novinové články se neuvádějí, irský odklad je doložen vyhláškou S.I. 423/2025. Britský
> pravopis jako hlas.

---

## 3. Náhled

**Klasika T** (tmavé grunge pozadí, bílé slovo nahoře, jeden předmět, žlutá otázka dole). 194 je
sudé, ale pokus S/T začíná až 195, takže se nestřídá. Návrh k vložení do obrázkového nástroje —
uživatel vybere a dodá, agent pak `thumbnail/PUVOD.md` a `render/thumbnail.jpg`.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28), stejně jako 175 |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 61 ze 71 scén je kresleno kódem (24 animací); 2 SDXL (S35 hospoda 17. stol., S67 přípitek) jsou malované ilustrace podle kotvy stylu. 8 archivních snímků (antická keramika, rukopisy, obrazy, rytina) upravených jen barevně a vsazených do rámu. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

---

## 6. Tagy

```
toast, drinking to health, cheers, alcohol and cancer, IARC Group 1, history of toasting, wassail, aqua vitae, Puritans, Massachusetts Bay, William Prynne, John Winthrop, Eubulus, moderate drinking, alcohol warning labels, Ireland
```

---

## 7. Závěrečná obrazovka a karta

- **Závěrečná obrazovka** v posledních 20 s (S69–S71): dlaždice **175** (S52 na něj odkazuje),
  druhý prvek odběr.
- **A obráceně: na závěrečnou obrazovku 175 dát 194** (navrhl uživatel 2026-12-10) — 175 má
  zavedený provoz a pošle diváky na nové video. Ručně ve Studiu, až 194 vyjde.
- **Karta** u S52 na 175 (vypíše `nahraj.py` i s časem).

---

## 8. Komentář kanálu

Otázka ze S71, zapsaná v `pripnute-komentare.md`; vloží ji timer (nebo `tools/komentare.py --jen 194`) po zveřejnění:

```
Do you still drink to people's health? And do you really need alcohol for it?
```
