# YouTube — 207 „How Do You Vaccinate a Wild Fox?“

Stav: **zveřejněno 2026-12-17 v 17:49**, komentář kanálu vložen (připnout ručně), metadata, lokalizace a titulky, náhled a playlist hotové; zbývají ruční kroky ve Studiu.
`script.md` (= `script 0.4.md`), 75 scén, 415,5 s (6:55).

| | |
|---|---|
| ID videa | `9wwRLwR0wFI` (https://youtu.be/9wwRLwR0wFI) |
| master | `render/final-en-207.mp4` |
| náhled | **T1** (liška s náplastí), `render/thumbnail.jpg`, původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S70–S72 (od 6:35), prvky **nahoru** (`zaver_check` OK, dole titulek) |
| karty | žádné |
| playlist | **`zeme`** (Planet Earth), vloženo 2026-12-16 |
| komentář kanálu | otázka ze S72, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/207-how-do-you-vaccinate-a-wild-fox
python tools/odkaz_web.py --repo --jen 207                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N, až po Codexu
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 207                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-207-how-do-you-vaccinate-a-wild-fox'
```

---

## 1. Titul

```
How Do You Vaccinate a Wild Fox?
```

> Wh-otázka, 32 znaků, z `project.json`, otázka ze S05. Odpověď (vakcína v návnadě) titul neprozradí.

---

## 2. Popis

```
In October 1978, people laid out thousands of chicken heads in a valley in the Swiss Alps. Inside each one was a small sachet of live, weakened rabies virus, and they were hoping the local foxes would eat it. So how do you vaccinate an animal you can't catch, and why would you even try?

This video follows fox rabies across Europe: from the wave that moved west out of Poland from 1939, through decades of shooting, trapping and gassing that failed almost everywhere, to the planes that helped put out an estimated 665 million baits by 2014. Along the way: why a fox has to bite the bait and not just swallow it, how its teeth show that it ate one, what the risk of all that live virus was, and where the method made no visible difference. And why rabies still kills tens of thousands of people every year.

A note on the numbers: the EU figure of fewer than ten rabies cases a year does not include cases in bats. In 2017, infected bats were counted separately, and there were 39 of them.

Sources: Müller et al. (2015, PLoS NTD); Mähl et al. (2014, Veterinary Research); Robardet et al. (2023); Te Kamp et al. (2020, Scientific Reports); Delcourt et al. (2022, Mammal Review); Aubert (1999, Rev Sci Tech); Eurosurveillance (2025); EFSA / ECDC One Health Zoonoses Reports (2021, 2025); World Health Organization; The History of Vaccines (2025); Works in Progress.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-do-you-vaccinate-a-wild-fox/

CHAPTERS
00:00 A valley full of chicken heads
00:30 What rabies does
00:51 From dogs to foxes
01:16 The obvious answer: fewer foxes
01:33 Why killing foxes failed
01:53 Another way to break the chain
02:24 A vaccine a fox would eat
02:45 Eggs, sausages, chicken heads
03:06 Back to the valley
03:28 Across a whole continent
04:01 How do you know a fox ate one?
04:39 What about all that live virus?
04:56 Where it worked, and where it didn't
05:24 Less rabies, more foxes
06:00 Is rabies still a problem?
06:34 The animal that comes when we call

IMAGE CREDITS
Red Fox (35411760745) — kuhnmi, CC BY 2.0
Renard en chasse — Lorisfrancey, CC BY-SA 4.0
Panorama du chablais Suisse — Hibrideacus, CC BY-SA 4.0
Oral vaccination — Smooth_O, CC BY 3.0
Junge Füchse — Bettina Huber, CC BY-SA 4.0
Renard roux en forêt — Baptried, CC BY-SA 4.0
All other archive images are in the public domain.
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/2.0, creativecommons.org/licenses/by/3.0, creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** Archivní snímky S10b, S23, S34, S42, S43, S63 jsou `CC BY*`, S41 a S52
> public domain (`sources.json`). Siluety jsou CC0, mapy Natural Earth (volné dílo).
>
> Kapitoly ze scén S01, S06, S10, S13, S16, S20, S26, S30, S34, S39, S45, S52, S55, S60, S65, S70
> (`work/timing.json`, zaokrouhleno dolů). 16 kapitol, nejkratší 17 s.
>
> Popis drží výhrady scénáře: vir živý, ale oslabený; „almost everywhere“ (S16); 665 milionů je odhad
> a letadla jen „helped“, protože část návnad se kladla ručně; Ukrajina „no visible difference“ (S55).
> „Less rabies, more foxes“ je souběh, ne příčina ([Delcourt], S61).

---

## 3. Náhled

Vybírá uživatel z konceptů T1–T3 (`notes.md`). Varianta **T, mimo pokus**.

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
| **byla použita AI** | **ne.** 67 ze 75 scén je kresleno kódem (24 animací), 8 archivních snímků (S10b, S23, S34, S41, S42, S43, S52, S63) upravených jen barevně, žádná scéna SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **6:35** (stopáž 415,5 s; S70 začíná 6:34, S72 s otázkou do komentářů 6:44).
`zaver_check` hlásí S70–S72 OK, dole je titulek, takže prvky **nahoru**. Dlaždice:
„nejlepší pro diváka“.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
how do you vaccinate a wild fox, rabies, fox rabies, oral rabies vaccine, wildlife vaccination,
rabies vaccine bait, rabies in Europe, rabies eradication, red fox, Switzerland rabies 1978,
chicken head vaccine, Franz Steck, tetracycline teeth, how rabies spreads, herd immunity,
animal diseases, science explained, there's more to it
```

---

## 7. Playlist

**`zeme`** (Planet Earth — What We're Doing to It), kde je i 200 o můrách. Potvrzeno a vloženo 2026-12-16.

---

## 8. Komentář kanálu (otázka ze S72)

Vloží `komentare.py` až po zveřejnění (zdroj `pripnute-komentare.md`); připnout ručně:

```
Vaccinating foxes pushed rabies out of most of Europe. If you could stop one disease in wild animals before it ever reached us, which one would you choose?

(A note on the numbers: the "fewer than ten cases a year" in the EU doesn't include cases in bats, which are counted separately. In 2017, there were 39 of them.)
```
