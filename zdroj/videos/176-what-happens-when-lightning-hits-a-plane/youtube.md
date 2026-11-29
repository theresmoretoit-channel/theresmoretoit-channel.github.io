# YouTube — 176 „What Happens When Lightning Hits a Plane?“

Stav: **nahráno** (2026-11-28, MP4 ručně ve Studiu). Přes API nastavení, popis, tagy, náhled, lokalizace 13, titulky 15 stop (ASR nebyl). **Playlist `bezne` spadl na kvótě — dobrat po 9:00 dalšího dne** (`python tools/playlisty.py --jen bezne`). Draft kola 2 schválený uživatelem
(2026-11-28), `script 0.6.md` = `script.md`, 71 scén, 10:10.

| | |
|---|---|
| ID videa | `yyFJzfm60d8` — https://www.youtube.com/watch?v=yyFJzfm60d8 |
| master | `render/final-en-176.mp4` (gamepc, 556 s renderu, 610,3 s, −14,0 LUFS, peak −1,1 dB, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — C1 (letadlo a blesk do nosu, `LIGHTNING` / `NOW WHAT?`) přes obrázkový nástroj, viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`; překlady 1× Codex (cs zvlášť po kole 2) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S59–S60 (od 09:50), **horní polovina** (níž) |
| karty | žádné |
| playlist | **`bezne`** (potvrdil uživatel 2026-11-28; v `playlisty.json`, na YouTube zatím ne — kvóta) |
| komentář kanálu | otázka ze S60, v `pripnute-komentare.md`; vloží timer po zveřejnění |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/176-what-happens-when-lightning-hits-a-plane
python tools/nahraj.py $V --k-videu=yyFJzfm60d8 --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 176                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-176-what-happens-when-lightning-hits-a-plane'
```

---

## 1. Titul

```
What Happens When Lightning Hits a Plane?
```

---

## 2. Popis

```
A typical passenger jet is hit by lightning about once a year. For the people on board it usually means a flash outside the window and a loud bang, and then the flight carries on. That's odd, when a strong bolt can carry 200,000 amps and the plane is carrying tonnes of fuel, much of it inside the wings.

This video follows the current from the cloud, through the plane and out again. How scientists in Florida make lightning on purpose with a small rocket and a copper wire, how a plane can set off lightning of its own, what happened to Apollo 12 thirty-six seconds after launch, why a struck plane is left with a line of burn marks like stitches, how one lightning strike in 1963 changed the rules for every fuel tank, and why carbon-fibre airliners had to have their metal cage built back in.

Sources: Airbus, Safety First: Lightning strikes (2023); FAA, Lessons Learned: Pan Am Flight 214; Civil Aeronautics Board, Aircraft Accident Report: Pan American World Airways Boeing 707-121, Elkton, Maryland (1965); Federal Register 83 FR 47548 (2018), 14 CFR § 25.954 Fuel system lightning protection; 14 CFR § 25.981 Fuel tank ignition prevention; FAA, Fuel Tank Flammability Reduction rule (2008); Flight Safety Foundation, Aviation Safety World (June 2010); U.S. National Weather Service, Lightning and airplanes; Science News, Like a Bolt from Above; Journal of Geophysical Research, Aircraft charging and its influence on triggered lightning; NASA, Apollo 12 mission; Boeing, 787 Dreamliner composites; U.S. Government Accountability Office (composite aircraft); IEEE Spectrum (Boeing 787 wing lightning protection).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-happens-when-lightning-hits-a-plane/

CHAPTERS
00:00 Hit about once a year
00:55 Making lightning on purpose
01:37 A plane is a long, thin conductor
02:23 Apollo 12
02:58 Where the current goes
04:03 Protecting the electronics
04:45 Lightning zones and tests
05:29 The danger inside the wings
05:42 Pan Am Flight 214
06:34 Three paths to the fuel
07:23 TWA 800 and nitrogen
08:01 Composite airliners
09:20 Back to the start

IMAGE CREDITS
Apollo 12 launch — NASA, public domain
via NASA Image and Video Library
```

> **Blok se kopíruje CELÝ.** Jediný archivní snímek je S21 (NASA, `S69-58884`), volné dílo vlády
> USA — atribuce není povinná, uvedená je ze slušnosti. V `sources.json` žádné `CC BY*`.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 176` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S10, S15, S21, S23, S28b, S31, S35, S37, S41d, S44, S47, S55
> (`work/timing.json`, zaokrouhleno dolů), je jich 13, první na 00:00, nejkratší 13 s (S35 → S37).
> Zdroje z `factcheck.md`, sekce „Zdroje“. Popis jmenuje, že letadlo blesk umí spustit — video to
> říká v 0:17, takže to žádnou pointu nevyzradí; náhled to neukazuje.

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept C1, dodal uživatel 2026-11-28 (`thumbnail/c1-chatgpt.png`).
Nesmí prozradit, že blesk spouští samo letadlo; nese ho jen jeden blesk shora do nosu a otázka.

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
| **byla použita AI** | **ne**. 66 ze 71 scén je kreslených kódem, 1 archivní snímek upravený jen barevně (S21, start Apolla 12, NASA). S05, S10, S20 a S34 jsou malované ilustrace ze SDXL (okénko v dešti, borový les na Floridě jako olejová skica, vrstva dešťových mraků, osamělý bouřkový oblak), ne skutečné místo ani událost. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **09:50** (stopáž 610,3 s; S59 začíná 09:49, S60 09:58). `zaver_check` hlásí S59–S60 OK, spodní
rohy jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh **169 *Why Aren't
Planes Faster Than in the 1970s?*** (letectví), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
what happens when lightning hits a plane, lightning strike, airplane lightning, plane struck by
lightning, aircraft lightning protection, triggered lightning, rocket triggered lightning, apollo 12
lightning, faraday cage, pan am flight 214, twa flight 800, fuel tank safety, fuel tank inerting,
boeing 787, carbon fibre composite, aviation safety, how planes work, there's more to it
```

---

## 7. Playlist

**`bezne`** (*Ordinary Things, Awkward Questions*), za 169 o letadlech. Potvrdil uživatel 2026-11-28.

---

## 8. Komentář kanálu (otázka ze S60)

```
If lightning hit your plane, would you want the pilot to tell you, or would you rather not know?
```
