# YouTube — 218 „How Do You Keep Data for Fifty Years?“

Stav: **nahráno znovu 2026-12-26, naplánováno na 30. 12. 2026 20:00**, https://youtu.be/MxMQdEqaOJk (první nahrání smazané 2026-12-25). `script.md` 0.4, 72 scén + 7 s karta autora = 578 s (9:38).

| | |
|---|---|
| master | `render/final-en-218.mp4` |
| náhled | `render/thumbnail.jpg` (T1), původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S68–S70 (od 9:18), prvky **nahoru** (diagramy kreslí jen dole), dlaždice **155** (pásky) |
| karta | S30 v 3:50 → 182 (diskety v jaderném arzenálu: vymírající stroj) |
| playlist | **`pocitace`** |
| komentář kanálu | otázka ze S70, viz bod 8 |

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj `en-US`.

---

## 1. Titul

```
How Do You Keep Data for Fifty Years?
```

---

## 2. Popis

```
In 1986, more than a million people in Britain helped to fill a time capsule on two laser discs. Fifteen years later, a newspaper called the discs unreadable, while a book about nine hundred years old was fine. So if you want somebody to open your photos in fifty years, what should you save them on?

That turns out to be the wrong question. Data can die in three different ways, and the disc you choose only helps with one of them. We look at hard drives, at a disc that promises a thousand years, at two ways to store photographs, both from 1992, and at a manuscript that burned in 1943 and can still be read.

I still have loads of CDs, DVDs and Blu-rays at home. How much longer will they stay readable? I've copied the data to hard drives, which I set up as a RAID 1 array. But I have to keep checking and replacing the drives, and keep one backup away from home as well.

Is there any way at all to store data for longer? Neither paper nor stone tablets can hold that much. Maybe not many people worry about this any more, now that we have the cloud. But even the cloud may not be a reliable answer.

A few notes on what isn't certain. The hard drive figures are an estimate Backblaze published in 2021, for drives running in a data centre. Newer drives seem to last longer. Our odds of losing two drives use that estimate and assume that each drive fails on its own. And lifetimes such as a hundred or a thousand years are forecasts from short tests in hot, humid chambers.

Sources:
BBC, The Story of the Domesday Project: https://web.archive.org/web/20180322214745/http://www.bbc.co.uk/history/domesday/story
Andy Finney, The Domesday Project: https://www.atsf.co.uk/dottext/domesday.html
The National Archives, Domesday Book, a brief material history: https://web.archive.org/web/20250617104418/https://blog.nationalarchives.gov.uk/domesday-book-brief-material-history/
Backblaze, How Long Do Disk Drives Last? (2021): https://www.backblaze.com/blog/how-long-do-disk-drives-last/
Backblaze, Are Hard Drives Getting Better? (2025): https://www.backblaze.com/blog/are-hard-drives-getting-better-lets-revisit-the-bathtub-curve/
NIST IR 8387, Digital Evidence Preservation (2022): https://nvlpubs.nist.gov/nistpubs/ir/2022/NIST.IR.8387.pdf
LNE, Accelerated aging of Syylex Glass Master Disc (2012): https://www.lne.fr/sites/default/files/inline-files/syylex-glass-dvd-accelerated-aging-report.pdf
Encyclopedia of Graphics File Formats, Kodak Photo CD: https://www.fileformat.info/format/photocd/egff.htm
R. Filangieri, Report on the Destruction by the Germans of the Depository of Priceless Historical Records of the Naples State Archives, American Archivist 7/4 (1944)

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

IMAGE CREDITS
M-DISC 01 — Asacyan, CC BY-SA 3.0
BBC Master AIV (Domesday System) — simon.inns, CC BY 2.0
Kodak photocd hg — Hannes Grobe, CC BY 3.0
via Wikimedia Commons, cropped and colour adjusted
Licences: creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/2.0, creativecommons.org/licenses/by/3.0
All other archive images are in the public domain.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-do-you-keep-data-for-fifty-years/

CHAPTERS
00:00 A million people, two discs
00:42 The discs or the book?
01:03 Three ways data can die
01:22 How long does a hard drive last?
02:12 The thousand-year disc
03:34 When the machine disappears
04:13 When nothing opens the file
05:27 Behind a locked door
05:47 A fire near Naples
06:36 Rescuing the BBC's discs
07:35 Looking after a book
08:02 Two drives and you
08:50 What to do at home
09:12 So how do you keep it?
09:27 A question for you
```

> Kapitoly ze scén S01, S06, S10, S12, S18, S28, S32, S40, S42, S47, S55, S59, S65, S67, S70 (`work/timing.json`, dolů).

---

## 3. Náhled

Varianta **T, mimo pokus**. `render/thumbnail.jpg` (T1), původ v `thumbnail/PUVOD.md`. Koncepty v `notes.md`, „Náhled“.

### A/B test ve Studiu (připraveno 2026-12-24, zakládá uživatel ručně)

| | titul | náhled |
|---|---|---|
| **A** (první, zůstane při neprůkazném výsledku) | How Do You Keep Data for Fifty Years? | `render/thumbnail.jpg` |
| B | Where Should You Keep Your Photos for Fifty Years? | `render/thumbnail-b.jpg` (`50 YEARS` / `CAN YOU OPEN IT?`, T2) |

Titul B: opora S09 a S64–S66; návrh agenta. Stav: **nastaven uživatelem znovu 2026-12-26**; dokud běží, na titul ani náhled přes API nesahat. Než se přes API sáhne na titul, popis, lokalizace nebo náhled,
přečti si `docs/thumbnail-styl.md`, „A/B test ve Studiu: jak ho založit“.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| pro děti | **ne** |
| **byla použita AI** | **ne.** 67 ze 72 scén je kresleno kódem, S05, S18, S29, S34 a S44b jsou archivní snímky upravené jen ořezem, kontrastem a sytostí. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

---

## 6. Tagy

```
how to store data long term, how long do hard drives last, data preservation, digital preservation, digital dark age, bbc domesday project,
domesday book, laserdisc, m-disc, backup photos, 3-2-1 backup, photo cd, kodak, jpeg, backblaze, bit rot, obsolete formats,
how to save photos forever, there's more to it
```

---

## 8. Komentář kanálu (otázka ze S70)

```
If your photos had to last 50 years, who would you trust to look after them?
```
