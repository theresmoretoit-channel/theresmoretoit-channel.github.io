# YouTube — 172 „Why Does America Use 120 Volts?“

Stav: **nahráno** (2026-11-27, MP4 ručně ve Studiu). Přes API nastavení, popis, tagy, náhled, lokalizace 13, titulky 15 stop (ASR nebyl), playlist `energie`. Draft schválený uživatelem („jinak dobrý“),
`script 0.3.md` = `script.md`, 75 scén, 11:18.

| | |
|---|---|
| ID videa | `6SSsQG9Eshc` — https://www.youtube.com/watch?v=6SSsQG9Eshc |
| master | `render/final-en-172.mp4` (207) |
| náhled | `render/thumbnail.jpg` — C1 (americká zásuvka, `120 VOLTS` / `WHY SO LOW?`) přes obrázkový nástroj, viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`; překlady 1× Codex |
| americká stopa | `render/audio-en-US.m4a` (`af_heart` 0,9554), ručně ve Studiu |
| závěrečná obrazovka | S74–S75 (od 10:58), **horní polovina** (níž) |
| karty | žádné |
| playlist | **`energie`** (zařazeno 2026-11-27, potvrdil uživatel) |
| komentář kanálu | otázka ze S75, v `pripnute-komentare.md` |
| shorty | návrh 01–03 čeká na výběr uživatele |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/172-why-does-america-use-120-volts
python tools/nahraj.py $V --k-videu=6SSsQG9Eshc --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 172                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-172-why-does-america-use-120-volts'
```

---

## 1. Titul

```
Why Does America Use 120 Volts?
```

---

## 2. Popis

```
Put a litre of cold water into a kettle in London and it boils in about two minutes. Do the same in New York and you'll wait about twice as long. The kettle isn't worse and the water isn't different. The difference is the number in the wall: about 230 volts in Britain, 120 in America.

This video follows that one number from the kettle to the power lines and back. Why a higher voltage does more with less copper, why almost every American house has 240 volts anyway, why nobody puts 400 volts in a living-room socket, why the lines over the hills carry hundreds of thousands of volts, and how a light bulb from 1882 ended up deciding what comes out of your wall.

Sources: U.S. Energy Information Administration, How much electricity is lost in transmission and distribution?; ETHW, Milestones: Pearl Street Station, 1882; C. Sulzberger, Edison and Pearl Street; Pennsylvania historical marker, Sunbury (1883); ECM, A History Lesson in Standardizing Voltage and Frequency; PG&E, Voltage Tolerance; UK Statutory Instrument 1994/3021 (Electricity Supply (Amendment) Regulations 1994); UK Power Networks, Voltage changes; Wikipedia, Mains electricity (citing T. P. Hughes, Networks of Power, 1983); Phase to Phase, Networks for Electricity Distribution; Schneider Electric, Electrical Installation Guide; IEC 60038 (standard voltages), IEC 60479-1 (effects of current on the human body), IEC 60309 (industrial plugs and sockets).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-does-america-use-120-volts/

CHAPTERS
00:00 A kettle in London and New York
00:48 Volts, amps and watts
01:28 Why current has a cost
02:26 America's hidden 240 volts
03:22 Is it about safety?
04:10 Why not 400 volts?
05:51 Power lines and a million times less heat
07:03 Poles or substations
07:55 A light bulb from 1882
09:07 Berlin doubles the voltage
09:51 Britain's change on paper
10:17 No perfect number

IMAGE CREDITS
Utility pole with transformer and power lines — Candeadly, CC BY 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by/4.0
All other archive images are in the public domain (Wikimedia Commons).
```

> **Blok se kopíruje CELÝ.** Povinná atribuce u S52 (jediné `CC BY*` v `sources.json`);
> S59 (Pearl Street) je public domain.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 172` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S13, S20, S27, S33, S43, S52, S58, S65, S69, S71 (`work/timing.json`,
> zaokrouhleno dolů), je jich 12, první na 00:00, nejkratší 26 s (S69 → S71). Zdroje z `factcheck.md`. Žárovku z roku 1882 prozrazuje už S07, takže ji popis smí jmenovat.

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept C1, dodal uživatel 2026-11-27. Nesmí prozradit pointu (žárovka 1882,
240 V v amerických domech); nese ji jen americká zásuvka a otázka.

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
| **byla použita AI** | **ne**. 71 ze 75 scén je kreslených kódem, 2 jsou archivní snímky upravené jen barevně (S52 sloup s transformátorem, S59 Pearl Street). S43 a S71 jsou malované ilustrace ze SDXL (stožáry vedení v kopcích, střechy staré ulice s dráty), ne skutečné místo ani událost. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:58** (stopáž 677,9 s; S74 začíná 10:53, S75 11:05). `zaver_check` hlásí S74–S75 OK, spodní
rohy jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh **049 *What Makes
a Battery Catch Fire?*** (téma energie, proud a teplo), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
why does america use 120 volts, 120 volts, 230 volts, 240 volts, mains voltage, voltage, electricity,
electric kettle, split phase, three phase, power grid, transmission lines, transformer, ohm's law,
resistive losses, thomas edison, pearl street station, war of the currents, uk vs us electricity,
there's more to it
```

---

## 7. Playlist

**`energie`** (*Energy — Where It Comes From and What It Costs*), potvrdil uživatel 2026-11-27, pozice 4.

---

## 8. Komentář kanálu (otázka ze S75)

```
If you were wiring a new country from scratch, with no old light bulbs to worry about, what voltage would you put in the wall?
```
