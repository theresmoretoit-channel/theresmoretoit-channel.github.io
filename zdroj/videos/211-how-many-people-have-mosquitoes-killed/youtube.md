# YouTube — 211 „How Many People Have Mosquitoes Killed?“

Stav: **předělané s kartou autora, znovu nahráno a ZVEŘEJNĚNO 2026-12-25** (popis, náhled, 13 lokalizací, 15 titulkových stop, playlist, komentář, web); staré `VlOrmAfxW7c` smazané. `script.md` 0.7, 67 scén + karta 8 s, 518 s (8:38).

| | |
|---|---|
| ID videa | `Nq2sSwOgwqM` |
| master | `render/final-en-211.mp4` |
| náhled | `render/thumbnail.jpg`, původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S53–S54 (od 8:18), prvky **nahoru** |
| karty | žádné |
| playlist | **`telo`**, zařazeno 2026-12-25 |
| komentář kanálu | osobní text + otázka ze S54, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/211-how-many-people-have-mosquitoes-killed
python tools/nahraj.py $V --k-videu=Nq2sSwOgwqM --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 211                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-211-how-many-people-have-mosquitoes-killed'
```

---

## 1. Titul

```
How Many People Have Mosquitoes Killed?
```

> Wh-otázka, 39 znaků, z `project.json`, zazní v S52. Odpověď titul neprozradí.

---

## 2. Popis

```
Mosquitoes have killed half of everyone who has ever lived. That's the claim, anyway. It has been in newspapers, on the radio and in a bestselling book, and it would mean more than 50 billion people. This video goes looking for whoever did the counting, and then tries the sum itself.

On the way there's a single sentence in Nature with no source, a gene that saves some children and costs others their lives, the reason the CDC is in Atlanta, and a country where malaria disappeared although hardly anyone fought it on purpose. And then a question that's easy to miss: when mosquitoes all but vanish for months at a time, where does malaria wait?

My English teacher suggested this topic, after hearing that malaria was responsible for the deaths of about 50% of all the people who have ever lived. And how many people have ever lived, anyway? That percentage would be a completely crazy number. It was worth looking into, and finding out how anyone arrived at it.

A note on the numbers: nobody knows how many people mosquitoes have killed. The test in this video is our own calculation, based on about 3.5 million deaths a year around 1930, the worst years we found global estimates for. It covers malaria only, not yellow fever, dengue or the other diseases mosquitoes carry, and it doesn't count deaths malaria caused indirectly. "One death in twenty" is a rough estimate from a BBC interview, not a published study.

Sources:
R. Carter, K. N. Mendis, Evolutionary and Historical Aspects of the Burden of Malaria, Clinical Microbiology Reviews (2002): https://pmc.ncbi.nlm.nih.gov/articles/PMC126857/
J. Whitfield, Portrait of a serial killer, Nature (2002): https://doi.org/10.1038/news021001-6
BBC, More or Less (5 October 2013): https://www.bbc.co.uk/programmes/p01hnv98
Population Reference Bureau, How Many People Have Ever Lived on Earth?: https://www.prb.org/articles/how-many-people-have-ever-lived-on-earth/
WHO, World Malaria Report 2026: https://www.who.int/teams/global-malaria-programme/reports/world-malaria-report-2026
L. Huldén et al., Endemic malaria: an 'indoor' disease in northern Europe, Malaria Journal (2005): https://doi.org/10.1186/1475-2875-4-19
C. M. Andrade et al., Increased circulation time of Plasmodium falciparum underlies persistent asymptomatic infection in the dry season, Nature Medicine (2020): https://doi.org/10.1038/s41591-020-1084-0

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-many-people-have-mosquitoes-killed/

CHAPTERS
00:00 Half of everyone?
00:25 Following the number back
01:09 Putting it to the test
01:53 The world 10,000 years ago
02:19 A more cautious estimate
02:47 How malaria kills
03:32 The gene that should have been rare
04:35 Isn't it a tropical disease?
05:02 Where it was worst
05:43 What changed?
06:15 The curious case of Finland
06:35 Why doesn't it just come back?
07:34 Breaking the chain
08:05 So how many people?
08:26 A question for you

IMAGE CREDITS
Micrographs showing sickle-cell anaemia — Wellcome Collection, CC BY 4.0
Cinchona shelf, Droguier de l'ISPB — Delphine Montagne, CC BY-SA 4.0
Eidolon helvum — Jan Vršovský, CC BY-SA 4.0
Gorilla gorilla gorilla — Tony King, CC BY 4.0
via Wikimedia Commons
creativecommons.org/licenses/by/4.0, creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** Povinnou atribuci mají S26b (Wellcome, CC BY 4.0), S43 (CC BY-SA 4.0), S47c (CC BY-SA 4.0)
> a S47d (CC BY 4.0), viz `sources.json`. Ostatní snímky (S12, S23, S26, S34b, S51) jsou volné dílo.
> Carter a Mendis odkazují na PMC: stránka vydavatele automatické dotazy odmítá.
>
> Kapitoly ze scén S01, S05, S10, S15, S17, S20, S26, S33, S36, S42, S46, S47b, S48, S52, S54 (`work/timing.json` + 8 s karty, zaokrouhleno dolů).

---

## 3. Náhled

Varianta **T, mimo pokus**, koncept T1 (`WANTED` / `HOW MANY VICTIMS?`), vybral uživatel. Původ a měření
v `thumbnail/PUVOD.md`, zadání v `notes.md`, „Náhled — koncepty T“.

### A/B test ve Studiu (připraveno 2026-12-24, zakládá uživatel ručně)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | How Many People Have Mosquitoes Killed? | `render/thumbnail.jpg` |
| B | Who Says Mosquitoes Killed Half of Everyone? | `render/thumbnail-b.jpg` (`HALF OF US` / `KILLED BY THIS?`) |

Titul B: opora S01–S09; návrh agenta. Stav: **starý test smazáním videa zanikl, po novém nahrání založit znovu**; dokud běží, na titul ani náhled přes API nesahat. Než se přes API sáhne na titul, popis, lokalizace nebo náhled,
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
| **byla použita AI** | **ne.** 58 z 67 scén je kresleno kódem, 9 archivních snímků (S12, S23, S26, S26b, S34b, S43, S47c, S47d, S51) upravených jen barevně, žádná scéna SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:18** (stopáž 518 s; S53 začíná 8:17, S54 s otázkou do komentářů 8:26).
Dole je kresba a titulek, prvky **nahoru**. Dlaždice: 207, nebo 201.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
how many people have mosquitoes killed, mosquitoes, malaria, half of all humans, deadliest animal, history of malaria,
sickle cell, Anthony Allison, Plasmodium falciparum, quinine, CDC Atlanta, malaria in Finland, malaria in Europe,
world malaria report, fact check, history of medicine, disease explained, there's more to it
```

---

## 7. Playlist

**`telo`** (Your Body, and How Long It Lasts), potvrdil uživatel 2026-12-19: video je o nemoci a o tom, co po ní zůstalo v našich genech.

---

## 8. Komentář kanálu (osobní text a otázka ze S54)

Vloží `komentare.py` až po zveřejnění (zdroj `pripnute-komentare.md`); připnout ručně:

```
My English teacher suggested this topic, after hearing that malaria was responsible for the deaths of about 50% of all the people who have ever lived. And how many people have ever lived, anyway? That percentage would be a completely crazy number. It was worth looking into, and finding out how anyone arrived at it.

What's the most surprising thing you learned about malaria, and did it change how you think about mosquitoes?
```
