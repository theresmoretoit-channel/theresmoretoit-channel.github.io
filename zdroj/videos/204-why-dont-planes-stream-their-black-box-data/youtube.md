# YouTube — 204 „Why Don't Planes Just Stream Their Black Box Data?“

Stav: **zveřejněno 2026-12-14** (nahráno týž den) (`WceiE7rmTM4`): MP4 ručně, přes API metadata, lokalizace 13 jazyků, 15 titulkových stop, ASR nebyl. Draft smazán. náhled T1. playlist `bezne`. **Zbývá:** ve Studiu americká stopa, závěrečná obrazovka a naplánování.
`script.md` (= `script 0.6.md`), 66 scén, 469,1 s (7:49).

| | |
|---|---|
| ID videa | `WceiE7rmTM4` |
| master | `render/final-en-204.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (skříňka na mořském dně), varianta **T, mimo pokus**; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`), ručně ve Studiu |
| závěrečná obrazovka | S64–S65 (od 7:29), prvky **nahoru** (`zaver_check` OK, dole titulek) |
| karty | žádné |
| playlist | **`letectvi`** (nový, *Flight — Why Planes Work the Way They Do*) + **`bezne`**, obojí vloženo 2026-12-14 |
| komentář kanálu | otázka ze S65, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a **zopakuj ruční ztlumení schwy v S52** (`note` ve storyboardu).

```bash
V=videos/204-why-dont-planes-stream-their-black-box-data
python tools/odkaz_web.py --repo --jen 204                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=WceiE7rmTM4 --bez-titulku  # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N, až po Codexu
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 204                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Don't Planes Just Stream Their Black Box Data?
```

> Wh-otázka, 50 znaků, z `project.json`. Je to ústřední otázka videa (S11). Odpověď (data nejsou
> problém; stream selže právě ve chvíli, kdy je nejvíc potřeba, a budoucnost je obojí) titul
> neprozradí.

---

## 2. Popis

```
In its last four minutes, Air France 447 sent twenty-four messages to the ground on its own, over a satellite. Yet finding its two flight recorders took four searches and almost two years, nearly four kilometres down. MH370's recorders have never been found. Today a passenger can stream video from their seat over the ocean. So why don't planes just send everything as they fly?

This video works through the reasons. The flight data is smaller than you'd think: in the classic recorder format, roughly the bandwidth of a basic phone call. The real costs are scale, paying for thousands of aircraft every minute just in case, and satellite links that for most of the jet age were slow, expensive and in places missing. The deeper problem is power: Jeju Air's recorders stopped about four minutes before impact. Then there's the cockpit voice recorder and why pilots protect it. Finally, what did change after Air France 447 and MH370: autonomous distress tracking, 90-day underwater beacons, 25-hour voice recorders and a recorder that floats.

Sources: BEA, Air France 447 investigation (2009–2012); BEA, Triggered Transmission of Flight Data, working group report (2011); ISASI 2011, BEA, Phoenix International and WHOI, search for AF447; ITU-T Focus Group on Aviation Applications of Cloud Computing (2016); Flight Safety Foundation (2008); ARAIB, preliminary findings on Jeju Air 2216 (2025); EUROCAE ED-112A and FAA TSO-C124; ICAO Annex 6 and Annex 13; ICAO A42-WP/331 (GADSS); EASA, underwater locating devices; US Federal Register, 25-hour cockpit voice recorder rule (2026); Starlink Aviation.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-dont-planes-stream-their-black-box-data/

CHAPTERS
00:00 Twenty-four messages, then silence
00:43 MH370 is still missing
00:56 The plane could already talk to the ground
01:16 Is it too much data?
01:55 Every plane, every minute
02:27 Satellites over the ocean
02:51 When the power fails
03:28 Built to survive
03:46 The cockpit voice recorder
04:28 Stream the right moment
05:16 Autonomous distress tracking
05:40 Where isn't what
06:02 The boxes changed
06:20 A recorder that floats
06:41 What about MH370?
07:16 A box or a stream?

IMAGE CREDITS
Boeing 777-200ER Malaysia AL (MAS) 9M-MRO — Laurent ERRERA; edit by Soerfm, CC BY-SA 2.0
Flightrecorders — YSSYguy, CC BY-SA 3.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/2.0, creativecommons.org/licenses/by-sa/3.0
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky podle `sources.json` jsou oba archivní (S08, S31);
> jiné archivní snímky video nemá, proto chybí věta o public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 204`, ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S10, S12, S18, S23, S25, S31, S34, S40, S46, S49, S52, S55, S58, S62
> (`work/timing.json`, začátky scén, zaokrouhleno dolů). 16 kapitol, první na 00:00, nejkratší
> 13 s (S08 → S10), poslední 33 s do konce.
>
> Popis drží výhrady scénáře: „in the classic recorder format“ (S16), Jeju „about four minutes“
> (S28) bez tvrzení o příčině (vyšetřování: podezření na ztrátu napájení); zdroje podle
> `factcheck.md`. Delta 1141 se nejmenuje (S38 doložen jen sekundárně).

---

## 3. Náhled

**T1 — oranžová skříňka napůl v písku mořského dna.** Nadpis `BLACK BOX`, otázka `WHY NOT STREAM IT?`.
Varianta **T, mimo pokus**; dodaný obrázek, úpravy a měření v `thumbnail/PUVOD.md`. Koncepty T1–T3 jsou
v `notes.md`, „Náhled — koncepty T“. Nahráno `thumbnails.set` 2026-12-14.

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
| **byla použita AI** | **ne.** 64 ze 66 scén je kresleno kódem (žádná SDXL); 2 archivní snímky (S08, S31) upravené jen barevně a vsazením do rámu. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **7:29** (stopáž 469,1 s; S64 začíná 7:28, S65 s otázkou do komentářů 7:39).
`zaver_check` hlásí S64–S65 OK, dole je titulek, takže prvky **nahoru**. Dlaždice:
**153 Why Is Flying So Safe Now?** (podle `notes.md`), nebo „nejlepší pro diváka“.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje.

---

## 6. Tagy

```
why don't planes stream black box data, black box, flight data recorder, cockpit voice recorder,
Air France 447, MH370, MH370 search, Jeju Air crash, black box streaming, aircraft tracking,
autonomous distress tracking, GADSS, deployable flight recorder, underwater locator beacon,
ACARS, satellite communication, aviation safety, plane crash investigation,
science explained, there's more to it
```

---

## 7. Playlist

**`letectvi`** + **`bezne`** — potvrdil uživatel 2026-12-14, vloženo `playlisty.py`. Playlist `letectvi` založen
týž den (12 videí, 079 první kvůli CTR 2,77 %); 118 MH17 do něj uživatel nechtěl. Táž letecká témata 153 (*Why Is Flying So Safe Now?*) a 176
leží v `bezne`; `Témata.fods` má „běžné?“.

---

## 8. Komentář kanálu (otázka ze S65)

Vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Would you feel any safer knowing your flight was being streamed to the ground the whole way?
```
