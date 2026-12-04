# YouTube — 188 „What Planet Could Be Hiding Beyond Neptune?“

Stav: **naplánováno na 2026-12-04 03:00** (`HgMdL-j66Zs`). Nahráno 2026-12-04 — metadata, náhled C1, 13 lokalizací, 15 stop titulků, playlist `vesmir`.
Ručně ve Studiu hotovo: závěrečná obrazovka, americká stopa. Komentář vloží `yt-komentare.timer` (21:15), připnout ručně.
`script.md`, 71 scén, 9:28. Shorty 01–03 zvlášť (`shorts/188-…/`).

| | |
|---|---|
| ID videa | `HgMdL-j66Zs` — https://youtu.be/HgMdL-j66Zs |
| master | `render/final-en-188.mp4` (herní PC 2026-12-03, 568,1 s, 1920×1080, −14 LUFS, dekódování čisté); animace S07, S09, S12, S22, S37, S38, S44, S51, S59 |
| náhled | `render/thumbnail.jpg` — C1 `8 PLANETS` / `OR ONE MORE?`; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`, nahráno (čeština schválena 2026-12-04) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S70–S71 (od 9:03), prvky **nahoru** |
| karty | žádné |
| playlist | **`vesmir`**, za 185 — potvrdil uživatel, v `playlisty.json` |
| komentář kanálu | otázka ze S71, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu `diagrams/gen/animace.py`.

```bash
V=videos/188-what-planet-could-be-hiding-beyond-neptune
python tools/odkaz_web.py --repo --jen 188                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=HgMdL-j66Zs --bez-titulku      # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 188                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
What Planet Could Be Hiding Beyond Neptune?
```

> Wh-otázka, 43 znaků. Recenze storyboardu doporučovala *What Is Hiding Beyond Neptune?*;
> platí titul, pod kterým je adresář (commit e29ff4561).

---

## 2. Popis

```
For more than a century, astronomers have suspected that something is hiding beyond Neptune. In November 2026, a new study gave one suspect a name: Planet X2, a world between one and two times the mass of Earth. Nobody has seen it, and nobody knows where to point a telescope. But in a computer, its gravity explains a lot.

This video follows the clues: the icy objects whose orbits Neptune can't explain, Sedna and its eleven-thousand-year orbit, how Neptune itself was found with pen and paper, Lowell's Planet X and the search for Planet Nine, how the new study rebuilt the Solar System in a computer, and why a planet out there would be so hard to see. Then it goes back to another planet that was once predicted the same way.

Sources: P. S. Lykawka, P. Bernardinelli, J. Horner, Signatures of an Earth-class planet in the distant Solar system, MNRAS (2026); K. Batygin, M. Brown, The Astronomical Journal (2016); P. Bernardinelli et al., The Planetary Science Journal (2020); K. Napier et al., The Planetary Science Journal (2021); Vera C. Rubin Observatory.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-planet-could-be-hiding-beyond-neptune/

CHAPTERS
00:00 Eight planets, or one more?
00:52 Past Neptune
02:06 Found by its gravity
03:08 Lowell's Planet X
03:35 Planet Nine
04:17 Planet X2
04:46 The Solar System in a computer
06:11 Why nobody has seen it
06:55 A reason to be careful
07:37 An older warning
08:34 Ten years of looking

IMAGE CREDITS
Vera C. Rubin Observatory, Night Light — Rubin Observatory/NOIRLab/NSF/AURA/B. Quint, CC BY 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Jediný `CC BY*` snímek je S66 (Rubin, *Night Light*). Le Verrier
> (S18, S58), Lowell (S24), desky objevu Pluta (S25) a Einstein (S62) jsou public domain.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 188` — ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S16, S24, S27, S32, S36, S47, S52, S58, S66 (`work/timing.json`,
> zaokrouhleno dolů), 11 kapitol, první na 00:00, nejkratší 27 s (S24 → S27).
> **Popis neprozrazuje pointu** (Vulkán neexistoval): „another planet that was once predicted the
> same way“ jen odkazuje na S06 (*Another never existed at all*), kapitola je *An older warning*.
> Zdroje podle `factcheck.md`: primární studie a články k Planet Nine; Wikipedie ne.
> Britský pravopis jako hlas.

---

## 3. Náhled

**Zatím není.** Princip z `docs/thumbnail-styl.md`: jeden koncept, otázka, ne odpověď.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex prošel všech 13 překladů, nálezy zapracované; **nahrávají se až po kontrole češtiny uživatelem.**

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 64 ze 71 scén je kreslených kódem, žádná SDXL (S47 je po dvou kolech diagram). Šest archivních snímků upravených jen barevně (Le Verrier, Lowell, desky objevu Pluta, Einstein, fotka observatoře Rubin). Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:03** (stopáž 568,1 s; S70 začíná 9:03, S71 je otázka do komentářů). `zaver_check` hlásí
S70 i S71 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **185 *Why Does Neptune Have the
Fastest Winds?*** (o téže planetě, stejné publikum), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
Planet X2, Planet Nine, planet beyond Neptune, Sedna, Kuiper Belt, trans-Neptunian objects,
Vulcan planet, Le Verrier, discovery of Neptune, Vera Rubin Observatory, LSST, Solar System,
hidden planet, astronomy explained, space, there's more to it
```

---

## 7. Playlist

Návrh **`vesmir`**, na konec (za 185). **Potvrdit**, pak zapsat slug do `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S71)

Doplnit do `pripnute-komentare.md`:

```
If Rubin searches for ten years and finds nothing, would you call Planet X2 dead, or just better hidden?
```
