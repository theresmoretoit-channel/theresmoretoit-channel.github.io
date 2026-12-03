# YouTube — 187 „How Do You Fix an Internet Cable on the Ocean Floor?“

Stav: **naplánováno na 2026-12-03 21:00** (místo 171). Nahráno 2026-12-03 — metadata, náhled, 13 lokalizací, 15 stop titulků, playlist `legacy`.
Draft schválen 2026-12-03, `script 0.6.md` = `script.md`, 58 scén, 8:39. Titul potvrdil uživatel.
Ručně ve Studiu hotovo: závěrečná obrazovka, americká stopa, osvědčení. Shorty zvlášť.

| | |
|---|---|
| ID videa | `xG1Tdz-nurw` — https://youtu.be/xG1Tdz-nurw |
| master | `render/final-en-187.mp4` (207, 518,6 s, 1920×1080, −14 LUFS, dekódování čisté; S07 a S42 zkontrolovány na snímcích) |
| náhled | `render/thumbnail.jpg` — C1 `INTERNET` / `FIXED WITH A HOOK?`, kotvička drží kabel; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S57–S58 (od 8:19), prvky **nahoru** |
| karty | žádné (scénář na jiné video neodkazuje) |
| playlist | **`legacy`** (*Legacy Tech*), na konec — potvrdil uživatel, zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S58, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/187-how-do-you-fix-an-internet-cable-on-the-ocean-floor
python tools/odkaz_web.py --repo --jen 187                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=xG1Tdz-nurw --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 187                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-187-how-do-you-fix-an-internet-cable-on-the-ocean-floor'
```

---

## 1. Titul

```
How Do You Fix an Internet Cable on the Ocean Floor?
```

> Pracovní titul a slug sedí (wh-otázka, 52 znaků). Alternativa od ChatGPT: *How Do You Repair
> an Internet Cable at the Bottom of the Ocean?* (61 znaků, delší a ve výpisu se useká).
> Velké video k tématu (Cleo Abram) má *So You Just Cut A Deep Sea Internet Cable*.

---

## 2. Popis

```
Somewhere in the world, an undersea internet cable fails about two hundred times a year, nearly four times a week. Engineers on shore can work out how far along the cable the break is by timing an echo of light in the glass. And yet the repair still starts with a ship dragging a hook across the seabed, blind.

This video follows a deep-sea repair from start to finish: why a distance along the cable isn't a place on the map, why the crew cuts the cable on purpose before lifting it, how the glass fibres are welded back together on a moving ship, and what every repair leaves behind on the ocean floor. Then it goes back to a telegraph cable lost in the Atlantic in 1865.

Sources: S. Drew (TE SubCom), Problems Faced by Industry in Subsea Cable Repair, CIL/ICPC (2011); FCC CSRIC IV Working Group 8, Final Report: Spatial Separation (2014); Clare et al., Science (2023); International Cable Protection Committee; ITU, Submarine cable resilience; J. Dzieza, The cargo ships that repair the internet, The Verge (2024).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-do-you-fix-an-internet-cable-on-the-ocean-floor/

CHAPTERS
00:00 Five kilometres down
00:35 Four failures a week
01:19 Timing the echo
02:20 A hook on a long rope
02:47 Why not just lift it?
03:27 Cutting it on purpose
03:54 Hauling up the ends
04:54 Welding glass at sea
06:02 A mark on the seabed
06:51 Days, sometimes weeks
07:13 Nothing new

IMAGE CREDITS
Île de Bréhat (IMO 9247053) — Gordon Leggett, CC BY 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Jediný `CC BY*` snímek je S09 (kabelová loď *Île de Bréhat*,
> Gordon Leggett, CC BY 4.0). S51–S53 jsou kresby R. C. Dudleyho z MET, CC0. Ilustrace S42
> (`art/S42.png`) není archivní snímek a atribuci nepotřebuje (původ v `art/PUVOD.md`).
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 187` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S05, S10, S16, S20, S25, S28, S34, S42, S48, S50 (`work/timing.json`,
> zaokrouhleno dolů), je jich 11, první na 00:00, nejkratší 22 s (S48 → S50).
> Zdroje podle `factcheck.md`: primární a reportáž The Verge (z ní je oprava *Ocean Link* 2011);
> Wikipedie a sekundární portály ne.
> Popis neprozrazuje pointu S42–S46 (smyčka, kabel je delší) ani S54 (tentýž recept),
> jen vyjmenuje cesty, kterými video jde. „Cuts the cable on purpose“ zazní už v S04 (0:30).
> Britský pravopis jako hlas.

---

## 3. Náhled

**Vybráno C1** (2026-12-03): `render/thumbnail.jpg`, ocelová kotvička drží kabel na tmavém dně,
`INTERNET` / `FIXED WITH A HOOK?`. Původ, otisky: `thumbnail/PUVOD.md`, koncepty v `thumbnail/PROMPT.md`.
`thumb_check`: jas 62/172, saturace 167/172, kontrast 69/172; ve 150 px čitelné oba nápisy i kotvička.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Nahrávají se až po zapracování nálezů Codexu u všech 13 překladů.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 54 z 58 scén je kreslených kódem, žádná SDXL. Čtyři archivní snímky upravené jen barevně (S09 fotka kabelové lodi, S51–S53 kresby z roku 1865–66). S42 je plochá ilustrace (ChatGPT, `art/PUVOD.md`), ne fotorealismus. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:19** (stopáž 518,5 s; S57 začíná 8:13, S58 je otázka). `zaver_check` hlásí S57 i S58 OK,
dole je titulek — prvky **nahoru**. Dlaždice: návrh **098 *Why Do Drones Fly on a Wire?***
(optické vlákno, totéž publikum), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
undersea cable, submarine cable repair, internet cable, how is an undersea cable repaired,
cable ship, grapnel, fibre optic splicing, deep sea, ocean floor, Hunga Tonga eruption,
Tonga internet outage, Great Eastern, transatlantic telegraph cable, how the internet works,
engineering explained, there's more to it
```

---

## 7. Playlist

**`legacy`** (*Legacy Tech — The Old Systems Still Running Everything*), na konec (za 173).
Potvrdil uživatel, slug je v `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S58)

Je v `pripnute-komentare.md`:

```
Tonga waited 5 weeks for one ship. Should every country have a repair ship of its own, or is waiting part of the deal?
```
