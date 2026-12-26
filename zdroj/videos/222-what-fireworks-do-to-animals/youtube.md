# YouTube — 222 „What Do Fireworks Actually Do to Animals?“

Stav: **nahráno 2026-12-25** jako soukromé, https://youtu.be/tPByYIQdsnA; metadata, náhled A, 13 lokalizací, 15 titulkových stop a playlist hotové. Uživatel 2026-12-25 naklikal zbytek ve Studiu a naplánoval (termín ověřený z API). **Běží A/B/C test: přes API nesahat na titul, popis, lokalizace ani náhled.**

**Vychází 2026-12-31 v 18:00** (potvrdil uživatel 2026-12-25). `script.md` 0.6, s kartou autora 630,7 s (10:31).

> **Kapitoly i titulky počítají s kartou autora 7,0 s před S01.**

| | |
|---|---|
| master | `render/final-en-222.mp4` (2026-12-25, 53,9 MB, zkontrolovaný celý) |
| náhled | `render/thumbnail.jpg` (pes), varianty `-b` (husa) a `-c` (radar), viz „A/B/C test ve Studiu“ a `thumbnail/PUVOD.md` |
| závěrečná obrazovka | S52–S53b, dlaždici nedávat dolů (`zaver_check.py`); návrh dlaždice 200 (můry a světla) |
| playlist | `zeme`, vloženo |
| komentář kanálu | bod 7, text je i v `pripnute-komentare.md` |

---

## 1. Titul

```
What Do Fireworks Actually Do to Animals?
```

Otázka ze S04. Pracovní titul „What Fireworks Do to Animals“ je tvrzení, wh-otázky mají na kanálu lepší CTR. **Schválil uživatel 2026-12-25.**

### A/B/C test ve Studiu (zakládá uživatel ručně, jde to i u naplánovaného videa)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | What Do Fireworks Actually Do to Animals? | `render/thumbnail.jpg` (`FIREWORKS` / `FUN FOR WHO?`) |
| B | týž | `render/thumbnail-b.jpg` (`NEW YEAR` / `HAPPY FOR WHO?`) |
| C | týž | `render/thumbnail-c.jpg` (`MIDNIGHT` / `IS THAT RAIN?`) |

Titul je u všech stejný, aby se porovnávaly jen náhledy; u C navíc musí zůstat, bez něj se téma nepozná. Záložní druhý titul: *What Is New Year's Eve Like for Animals?*
**Test nastav až po `nahraj.py`, `lokalizace.py` a `titulky.py`.** Dokud běží, na titul, popis, lokalizace ani náhled přes API nesahat
(`docs/thumbnail-styl.md`, „A/B test ve Studiu: jak ho založit“). Když po Silvestru vyhraje B, náhled zestárne: tehdy zvážit A.

---

## 2. Popis

```
Imagine the loudest night of the year, and nobody has told you why. You probably know about the dog hiding under the table. But the strangest evidence of what fireworks do to animals came from a machine that was built to look for rain.

Some cities are switching to quieter fireworks, and my first thought was: why on earth would you do that? Fireworks can be beautiful. They're an experience. We're supposed to give up something this great because of some animals?

But then I looked more closely at how animals react and what can happen to them. And it really did make me wonder whether we could live without this kind of fun, or at least replace it with something else. That's what this video is about.

If your dog panics on fireworks night, talk to a vet well before the day. Training helps, and for dogs with a serious fear there is prescription medicine.

Three notes on what isn't certain. Nobody has proved that one night of fireworks changes how many birds survive the winter. What has been measured is the mass take-off, and the longer feeding for at least eleven days afterwards. In Beebe and in Rome, fireworks are the leading explanation, not a proven one. And we found no study that tested quieter fireworks or drone shows on birds.

Sources:
Riemer, fear of fireworks in dogs (2019): https://doi.org/10.1371/journal.pone.0218150
Gähwiler et al., home videos of dogs on New Year's Eve (2020): https://doi.org/10.1038/s41598-020-72841-7
Horse owners in Britain: https://doi.org/10.1017/awf.2026.10068
Gronqvist et al., horse owners in New Zealand (2016): https://doi.org/10.3390/ani6030020
British Horse Society, reported incidents: https://www.bhs.org.uk/about-us/latest-news/working-together-for-a-safer-fireworks-season/
Shamoun-Baranes et al., birds and fireworks on weather radar (2011): https://pmc.ncbi.nlm.nih.gov/articles/PMC3199162/
Hoekstra et al., how far the disturbance reaches (2023): https://doi.org/10.1002/fee.2694
Wascher et al., heart rate of geese (2022): https://doi.org/10.1093/conphys/coac050
Kölzsch et al., GPS-tracked geese over eight New Years (2022): https://doi.org/10.1111/conl.12927
SCWDS Briefs, the Beebe blackbirds (January 2011): https://vet.uga.edu/wp-content/uploads/2023/11/January-2011-Briefs.pdf
Weigand and McChesney, cormorant nests in California (2008): https://web.archive.org/web/20090510062814/http://www.blm.gov/pgdata/etc/medialib/blm/ca/pdf/coastal_monument.Par.31821.File.dat/Master%20Seabird%20Monitoring%20Final%20Report_2008.pdf
Bateman et al., review of fireworks and wildlife (2023): https://doi.org/10.1071/PC22040
Jarrett et al., waterbirds and a drone (2020): https://www.bto.org/our-science/publications/peer-reviewed-papers/behavioural-responses-non-breeding-waterbirds-drone
Dutch government, the rules since August 2026: https://www.rijksoverheid.nl/onderwerpen/vuurwerk/regels-vuurwerk

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-fireworks-do-to-animals/

CHAPTERS
00:00 The loudest night of the year
00:45 The dog under the table
01:52 The animals nobody is watching
02:12 A machine built to look for rain
02:45 Five past twelve
03:15 The champagne dip
03:48 Counting birds in the dark
04:21 Does it really matter?
05:24 One night in Beebe, Arkansas
06:21 Rome, ten years later
06:59 Not only New Year's Eve
07:37 A country that is trying to stop
08:20 A clue from the pandemic
08:49 What could help
09:31 If you have a dog
09:50 Back to the radar
10:16 A question for you
```

> Kapitoly ze scén S01, S05, S10, S12, S16, S20, S23, S27, S33, S37b, S38c, S39, S43, S46, S48, S50, S53, posunuté o 7 s.
> Osobní dva odstavce schválil uživatel 2026-12-25. Věta o lécích: [FDA](https://www.fda.gov/animal-veterinary/cvm-updates/fda-approves-first-drug-treat-noise-aversion-and-separation-anxiety-dogs) (lék na předpis pro strach psů z hluku; přes vyhledávač).
> Řádek s odkazem na web doplní `python tools/odkaz_web.py --repo --jen 222` po dopsání `youtube-preklady.md`.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| pro děti | **ne** |
| **byla použita AI** | **ne.** Všechny scény jsou kreslené kódem. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba i rány procedurální. |

---

## 6. Tagy

```
fireworks and animals, fireworks, new year's eve, dogs afraid of fireworks, cats and fireworks, horses and fireworks, birds and fireworks, weather radar birds, geese, bird migration radar, beebe arkansas, blackbirds, quiet fireworks, silent fireworks, drone show, fireworks ban, netherlands fireworks ban, wildlife, animal behaviour, there's more to it
```

---

## 7. Komentář kanálu (schválil uživatel 2026-12-25)

```
Some cities are switching to quieter fireworks, and my first thought was: why on earth would you do that? Fireworks can be beautiful. They're an experience. We're supposed to give up something this great because of some animals?

But then I looked more closely at how animals react and what can happen to them. And it really did make me wonder whether we could live without this kind of fun, or at least replace it with something else. That's what this video is about.

If the fireworks went away, what should midnight look like instead?
```
