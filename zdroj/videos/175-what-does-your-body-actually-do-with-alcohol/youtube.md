# YouTube — 175 „What Does Your Body Actually Do With Alcohol?“

Stav: **MP4 nahrané ručně ve Studiu** (2026-11-30), zbytek přes API. Draft schválený uživatelem
2026-11-30, `script 0.5.md` = `script.md` (+ S86 *Let me know in the comments.*), 86 scén, 11:52.

| | |
|---|---|
| ID videa | `NQexDhSXB7Q` — https://www.youtube.com/watch?v=NQexDhSXB7Q |
| master | `render/final-en-175.mp4` (herní PC, 646 s renderu, 712,4 s, 1920×1080, −14,0 LUFS, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — koncept B (`ALCOHOL` / `WHERE DOES IT GO?`), viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S84–S86 (od 11:26), **horní polovina** (níž) |
| karty | žádné |
| playlist | **`telo`** (Your Body, and How Long It Lasts) |
| komentář kanálu | otázka ze S86, v `pripnute-komentare.md`; vloží timer po zveřejnění |
| shorty | `shorts/175-…/01–03`, mastery hotové, termíny plánuje uživatel |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/175-what-does-your-body-actually-do-with-alcohol
python tools/nahraj.py $V --k-videu=NQexDhSXB7Q --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 175                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4 shorts/175-*/*/render/draft*.mp4
```

---

## 1. Titul

```
What Does Your Body Actually Do With Alcohol?
```

---

## 2. Popis

```
For some people, a single glass of beer is enough to turn their face bright red. It isn't an allergy and it isn't embarrassment: about one in twelve people on Earth carry a gene variant behind it. That red face turns out to say a lot about what alcohol does to everyone else.

This video follows one glass of beer through the body. Where the alcohol goes within minutes, why your body can't store it, how the liver breaks it down through acetaldehyde, a chemical more reactive than alcohol itself, and why coffee can't speed that up. Why fat builds up in the liver, why a hangover peaks when the alcohol is almost gone, and why alcohol is classified as a Group 1 carcinogen, alongside processed meat and solar radiation. Then the most famous claim of all, that a glass of red wine a day is good for your heart, and how a study of half a million people in China used the same gene that causes the red faces to test it.

This video is general information, not medical advice.

Sources: Brooks et al., The Alcohol Flushing Response: An Unrecognized Risk Factor for Esophageal Cancer from Alcohol Consumption, PLoS Medicine (2009); Millwood et al., Conventional and genetic evidence on alcohol and vascular disease aetiology: a prospective study of 500 000 men and women in China, The Lancet (2019); IARC Monographs Volume 100E, Personal Habits and Indoor Combustions (2012); U.S. National Cancer Institute, Alcohol and Cancer Risk (2025); Shaper, Wannamethee & Walker, Alcohol and mortality in British men: explaining the U-shaped curve, The Lancet (1988); Pittler, Verster & Ernst, Interventions for preventing or treating alcohol hangover: systematic review of randomised controlled trials, BMJ (2005); WHO Regional Office for Europe, No level of alcohol consumption is safe for our health (2023); U.S. National Institute on Alcohol Abuse and Alcoholism (NIAAA); NHS.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-does-your-body-actually-do-with-alcohol/

CHAPTERS
00:00 One beer, a red face
00:56 Following a glass of beer
02:00 The body can't store alcohol
02:15 Ethanol, acetaldehyde, acetate
03:13 Why some faces turn red
03:37 It can't be hurried
04:03 What it does to the liver
05:01 The toilet, and the hangover
05:27 Why dehydration isn't the answer
06:31 Alcohol and cancer
07:57 Back to the red faces
08:24 Is red wine good for your heart?
09:01 A natural experiment in China
10:21 So is one beer dangerous?
11:14 What your body does with it

IMAGE CREDITS
Fatty change liver - Lipid steatosis 10X — Department of Pathology, Calicut Medical College, CC BY-SA 4.0
IARC Nouveau Centre Exterieur 2 — Marion Moseby, CC BY-SA 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** Oba archivní snímky (S34 histologie, S49 budova IARC) jsou
> CC BY-SA 4.0, atribuce povinná a je uvnitř bloku. Jiné archivní snímky video nemá.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 175` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S09, S17, S19, S25, S28, S31, S37, S41, S48, S57, S60, S66, S76, S82
> (`work/timing.json`, zaokrouhleno dolů), je jich 15, první na 00:00, nejkratší 15 s (S17 → S19).
> Zdroje z `factcheck.md` (ověřené 🔎 a ty, které věcná kontrola uživatele citovala jménem).
> Popis neprozrazuje výsledek čínské studie (S73–S74) — jen že ji video ukáže. Věta „not medical
> advice“ je kvůli zdravotnímu tématu (notes.md: video nikomu neříká, ať nepije).

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept B, dodal uživatel 2026-11-30 (`thumbnail/b-chatgpt.png`).
Ptá se, kam alkohol jde; neprozradí acetaldehyd, gen ani výsledek studie.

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
| **byla použita AI** | **ne** — s jednou výhradou níž. 80 z 86 scén je kreslených kódem, 2 archivní snímky upravené jen barevně a výřezem (S34 histologie, S49 budova IARC). S37, S40 a S61 jsou malované ilustrace ze SDXL (stůl se sklenicemi, noční stolek, sklenka vína u okna). Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

> **Výhrada k S09:** pinta na pultu prázdné hospody vyšla ze SDXL skoro fotorealisticky
> (uživatel ji schválil i tak, notes.md 2026-11-28). Je to obecné zátiší, ne skutečné místo,
> osoba ani událost, takže podle pravidel YouTube označení nespouští. Odpověď v průvodci
> zadal uživatel při ručním nahrání.

### Závěrečná obrazovka

Od **11:26** (stopáž 712,3 s; S84 začíná 11:26, S85 11:33, S86 11:41). `zaver_check` hlásí
S84–S86 OK, spodní rohy jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh
**152 *Why Do Humans Keep Inventing Drugs?*** (alkohol a enzym ADH4 u předků lidoopů),
druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
what does alcohol do to your body, alcohol, alcohol metabolism, asian flush, alcohol flush reaction,
acetaldehyde, ALDH2, liver, fatty liver, hangover, why do hangovers happen, alcohol and cancer,
group 1 carcinogen, red wine heart, sick quitters, mendelian randomization, health explained,
science explained, there's more to it
```

---

## 7. Playlist

**`telo`** — *Your Body, and How Long It Lasts* (vedle 051, 030, 134, 105). Zapsáno do
`playlisty.json` na konec seznamu.

---

## 8. Komentář kanálu (otázka ze S86)

```
Did you know that there's no healthy amount of alcohol, and that it's a Group 1 carcinogen?
```
