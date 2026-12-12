# YouTube — 198 „How Do You Find a Plane That Radar Can't See?“

Stav: **nahráno** (`BEx94owgomM`, 2026-12-11): nastavení, popis, tagy, náhled T1, lokalizace 13 jazyků,
titulky 15 stop (ASR nebyl), playlist `fyzika`. Master `render/final-en-198.mp4` (.207, ověřen `ffmpeg -f null`).
`script.md` (= `script 0.4.md`), 70 scén, 514,3 s (8:34).

| | |
|---|---|
| ID videa | `BEx94owgomM` |
| master | `render/final-en-198.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (F-117, `STEALTH / HOW TO FIND IT?`), vybral uživatel 2026-12-11; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — **až po Codexu nad všemi překlady** |
| americká stopa | `render/audio-en-US.m4a` — **pustit znovu `us_stopa.py`** (stará má výslovnost Pardubic před opravou), ručně ve Studiu |
| závěrečná obrazovka | S69–S70 (od 8:14), prvky **nahoru** (dole je titulek, `zaver_check` OK) |
| karty | žádné (scénář neodkazuje na jiné video) |
| playlist | **`fyzika`** (potvrdil uživatel 2026-12-11), zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S70, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/198-how-do-you-find-a-plane-that-radar-cant-see
python tools/odkaz_web.py --repo --jen 198                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 198                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-198-how-do-you-find-a-plane-that-radar-cant-see'
```

---

## 1. Titul

```
How Do You Find a Plane That Radar Can't See?
```

> Wh-otázka, 45 znaků; je to zároveň ústřední otázka videa (S06 = S66), takže titul nic
> nevyzrazuje — odpověď (najít jde, zamířit je těžké) je až v S68.

---

## 2. Popis

```
On 27 March 1999, an American F-117 was flying over Serbia. It was a plane designed so that radar would barely notice it, and it was brought down by a missile system that entered service in 1961. So how do you find a plane that radar can't see?

This video follows the radar echo. What stealth actually does to it, why an echo ten thousand times weaker only means the plane has to come ten times closer, and what the battery commander, Zoltán Dani, said about that night years later. Then the other ways people have tried: radars with waves two metres long, receivers placed where the echo goes, radio shadows, passive radar that uses FM and TV broadcasts, and the Czech systems Tamara and VERA, which listen to the plane itself. Which of them can find a stealth plane, and which can actually aim at one?

Sources: D. L. Haulman, Manned Aircraft Losses, Yugoslavia 1994–1999 (Air Force Historical Research Agency); interview with Lt Col Dale Zelko, Nighthawks (F-117 Stealth Fighter Association, 2007); interview with Zoltán Dani, Kurir (2018); "Noć kad je pao F-117", Vreme; AP interview with Zoltán Dani (2005); J. A. Tirpak, "Two Decades of Stealth", Air Force Magazine (2001); K. Zikidis, A. Skondras, C. Tokas, "Low Observable Principles, Stealth Aircraft and Anti-Stealth Technologies", Journal of Computations & Modelling (2014); R. M. O'Donnell, Introduction to Radar Systems, MIT Lincoln Laboratory (2002); B. R. Rich, L. Janos, Skunk Works (1994); Defense News (2019); Jamestown Foundation, China Brief (2005).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-do-you-find-a-plane-that-radar-cant-see/

CHAPTERS
00:00 The night an F-117 was shot down
00:31 "Only less visible ones"
00:49 The fourth-power rule
01:38 What stealth actually does
02:04 Long waves
02:41 Why not use long waves everywhere?
03:17 Back to that night in Serbia
04:11 The modification that never was
04:50 Put the receiver somewhere else
05:17 The radio shadow
05:46 Radar that transmits nothing
06:46 Listening to the plane itself
07:07 Tamara and VERA
07:51 So how do you find it?

IMAGE CREDITS
S-125 vojni muzej — Srđan Popović, CC BY-SA 4.0
F-117 Canopy (shot down over Serbia 1999, Museum of Aviation, Belgrade) — Petar Milošević, CC BY-SA 4.0
P-18 air defense radar system-1 — ShinePhantom, CC BY-SA 3.0
F-35, ILA 2018, Schonefeld (1X7A5427) — Matti Blume, CC BY-SA 4.0
KRTP-86 Tamara, VTM Lešany — RomanM82, CC BY-SA 3.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by-sa/3.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímky podle `sources.json`: S03, S05, S22, S55, S61
> (vše CC BY-SA). S02 (F-117 zepředu, Staff Sgt. Aaron Allmon II) je public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 198`, ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S09, S17, S22, S26, S31, S38, S42, S47, S51, S58, S61, S66
> (`work/timing.json`, začátky scén včetně `lead_in` 0,15 s, zaokrouhleno dolů). 14 kapitol,
> první na 00:00, nejkratší 18 s (S07 → S09), poslední 43 s do konce.
>
> **Popis neprozrazuje odpověď** (najít jde, zamířit je těžké; stealth kupuje odstup): uvádí
> 1999 a metody, ale pointu nechává v otázce. Zdroje podle `factcheck.md` a `reserse.md`
> (primární a doložené; Wikipedie ne). Britský pravopis jako hlas.

---

## 3. Náhled

**Varianta T** (tmavá šablona; 198 je sudé, `docs/thumbnail-styl.md`, „Pokus od 2026-12-07“).
Zapsat do `thumbnail/PUVOD.md` řádkem `Varianta pokusu: T`. Dva koncepty, vybírá uživatel:

**T1 — letoun.** Nadpis `STEALTH`, otázka `HOW TO FIND IT?` (4 slova).

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: a black F-117 Nighthawk stealth
jet seen from slightly above and in front, its flat angular faceted panels
and V-shaped tail catching sharp white highlights so that every facet edge
reads clearly against the dark ground. Sharply lit, glossy, filling
roughly the middle third of the frame. Nothing else in the shot — no
other aircraft, no sky, no props, no hands, no logos.

Top of frame: the word STEALTH in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question HOW TO FIND IT? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright highlights against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — radarová obrazovka.** Nadpis `STEALTH`, otázka `WHERE IS IT?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone). In the
centre, one single subject: a round glowing green radar screen with a
bright sweep line and faint range rings, completely empty except for one
tiny, very faint blip near the edge. Sharp, bright green glow, filling
roughly the middle third of the frame. Nothing else in the shot — no
console, no buttons, no hands, no logos.

Top of frame: the word STEALTH in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHERE IS IT? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Hlídat: u T1 musí ve 150 px být poznat **F-117** (lomené plochy, ocasní plochy do V),
> ne obecná stíhačka nebo B-2; černý letoun na tmavém pozadí potřebuje ostré světlé hrany,
> jinak splyne. U T2 nesmí nástroj nakreslit víc ozvěn ani letadlo na obrazovce. Ani jeden
> koncept neprozrazuje odpověď (dlouhé vlny / najít vs. zamířit). Po dodání: `-strip`,
> 1280×720, `thumb_check.py`, `thumbnail/PUVOD.md`, pak `thumbnails.set` (50).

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
| **byla použita AI** | **ne.** 63 ze 70 scén je kresleno kódem (18 animací); 1 SDXL scéna (S31) je malovaná ilustrace podle kotvy stylu. Šest archivních snímků (F-117, S-125, kabina F-117, P-18, F-35, Tamara) upravených jen barevně a vsazených do rámu. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:14** (stopáž 514,3 s; S69 začíná 8:13, S70 s otázkou do komentářů 8:23). `zaver_check`
hlásí S69 i S70 OK, dole je titulek — prvky **nahoru**. Dlaždice podle `notes.md`:
**131 Why Is the B-52 Still Flying 70 Years Later?** (zmiňuje B-2 a B-21), nebo **176 What
Happens When Lightning Hits a Plane?**; druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
how do you find a stealth plane, stealth, stealth aircraft, F-117, F-117 shootdown 1999,
Zoltán Dani, S-125, radar, radar cross section, radar equation, low frequency radar,
VHF radar, bistatic radar, multistatic radar, forward scatter, passive radar, F-35,
Tamara, VERA, Pardubice, anti-stealth, physics explained, there's more to it
```

---

## 7. Playlist

**`fyzika`** (*Physics That Sounds Simple Until You Ask*), na konec; potvrdil uživatel 2026-12-11.

---

## 8. Komentář kanálu (otázka ze S70)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
If stealth only buys distance and time, is it still worth what it costs?
```
