# YouTube — 209 „What Does a Plane Do When Its Computers Disagree?“

Stav: **zveřejněno 2026-12-19** (popis, náhled, 13 lokalizací, 15 titulkových stop, playlist). `script.md` 0.3, 85 scén, 601 s (10:01).

| | |
|---|---|
| ID videa | `el4R8QLDcMM` |
| master | `render/final-en-209.mp4` |
| náhled | `render/thumbnail.jpg`, původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S82b–S83 (od 9:41), prvky **nahoru** |
| karty | žádné |
| playlist | **`letectvi`**, zařazeno 2026-12-19 |
| komentář kanálu | otázka ze S83, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/209-what-does-a-plane-do-when-its-computers-disagree
python tools/nahraj.py $V --k-videu=el4R8QLDcMM --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 209                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-209-what-does-a-plane-do-when-its-computers-disagree'
```

---

## 1. Titul

```
What Does a Plane Do When Its Computers Disagree?
```

> Wh-otázka, 49 znaků, z `project.json`, otázka ze S07 a S81. Odpověď titul neprozradí.

---

## 2. Popis

```
On 1 August 2005, a Boeing 777 climbing out of Perth told its pilots that it was flying almost too fast and almost too slow, at the same moment. Three years later, an Airbus A330 over the Indian Ocean pushed its own nose down, twice, and at least 119 people were injured. Both times, the plane had trusted a number that wasn't true.

Airliners are built for exactly this. They ask more than one computer, compare the answers and drop the one that's wrong. This video looks at how that works, why a majority can't always be trusted, and why a very good plan wasn't enough on these two flights. Then the harder question: once you've stopped trusting a computer, when do you trust it again?

A note on the details: the flights were Malaysia Airlines 124 (2005) and Qantas 72 (2008). The A330's flight recorder was too slow to catch every reading, so part of that story comes from simulations that matched what the plane did. The figure of 28 million flying hours covers the A330 and the A340 together.

Sources:
ATSB, In-flight upset event, 240 km north-west of Perth, WA, Boeing Company 777-200, 1 August 2005 (200503722): https://web.archive.org/web/2016/http://www.atsb.gov.au/media/24550/aair200503722_001.pdf
ATSB, In-flight upset, 154 km west of Learmonth, WA, 7 October 2008, Airbus A330-303 (AO-2008-070): https://web.archive.org/web/2020/https://www.atsb.gov.au/media/3532398/ao2008070.pdf
G. Bartley, Boeing B-777: Fly-By-Wire Flight Controls, The Avionics Handbook

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-does-a-plane-do-when-its-computers-disagree/

CHAPTERS
00:00 Too fast and too slow at once
00:39 Ask three, take the middle one
01:28 What if all three are wrong?
01:50 When only two are left
02:18 The sensor that kept shouting
03:10 The second failure
03:46 The check nobody needed
04:24 Three small vanes on an A330
05:03 Why not just take the middle?
06:06 Sixteen years without a problem
06:37 1.2 seconds later
07:13 Two seconds of nothing
07:53 Leaving more to the pilots
08:35 Two teams, one specification
08:51 Two different ways to go wrong
09:28 When do you trust it again?

IMAGE CREDITS
Boeing 777-200ER cockpit — Bill Abbott, CC BY-SA 2.0
Aircraft Seatbelt — Christopher Doyle, CC BY-SA 2.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/2.0
```

> **Blok se kopíruje CELÝ.** Povinnou atribuci mají S02 a S67 (CC BY-SA 2.0, `sources.json`); S43 je volné dílo.
> Odkazy na zprávy ATSB vedou do webového archivu: stránky úřadu automatickému dotazu neodpověděly.
>
> Kapitoly ze scén S01, S07, S14, S17, S21, S29, S36, S42, S47, S55, S59, S64, S69, S75, S77, S82 (`work/timing.json`, zaokrouhleno dolů).
>
> Letecké společnosti a čísla letů jsou schválně jen v popisu, ne v hlase ani v obraze.

---

## 3. Náhled

Varianta **T, mimo pokus**, koncept T2 (`THEY DISAGREE` / `WHICH ONE LIES?`), vybral uživatel. Původ a měření
v `thumbnail/PUVOD.md`, zadání v `notes.md`, „Náhled — koncepty T“.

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
| **byla použita AI** | **ne.** 82 z 85 scén je kresleno kódem, 3 archivní snímky (S02, S43, S67) upravené jen barevně, žádná scéna SDXL. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:41** (stopáž 601 s; S82b začíná 9:38, S82c 9:43, S83 s otázkou do komentářů 9:51).
Dole je kresba a titulek, prvky **nahoru**. Dlaždice: 208, nebo 204.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
what does a plane do when its computers disagree, flight computers, fly by wire, Boeing 777, Airbus A330,
Qantas 72, QF72, Malaysia Airlines 124, MH124, angle of attack sensor, stall protection,
triple redundancy, median voting, redundancy, flight control computer, software bug, aviation safety,
aviation explained, why planes are safe, there's more to it
```

---

## 7. Playlist

**`letectvi`** (Flight — Why Planes Work the Way They Do). Potvrdil uživatel 2026-12-19.

---

## 8. Komentář kanálu (otázka ze S83)

Vloží `komentare.py` až po zveřejnění (zdroj `pripnute-komentare.md`); připnout ručně:

```
When the pilot and the computer disagree, who should have the last word? And would your answer change if you were sitting in the back?
```
