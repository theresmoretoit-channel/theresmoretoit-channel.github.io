# YouTube — 186 „Why Can't Some People Picture Anything?“

Stav: **nahráno, soukromé** (2026-12-02) — metadata, náhled, 13 lokalizací, 15 stop titulků, playlist `mysli`. Shorty zvlášť. Draft schválen 2026-12-02, `script 0.7.md` = `script.md`,
46 scén, 7:25. Titul potvrdil uživatel 2026-12-02.

| | |
|---|---|
| ID videa | `IgCwwcqCcpA` — https://youtu.be/IgCwwcqCcpA |
| master | `render/final-en-186.mp4` (herní PC, 445,0 s, 1920×1080, dekódování čisté) |
| náhled | `render/thumbnail.jpg` — C1 `PICTURE IT` / `SEE ANYTHING?`, jablko napůl rozpadlé do teček; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`, všechny prošly Codexem |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S44–S45 (od 7:05), prvky **nahoru** |
| karty | žádné (scénář na jiné video neodkazuje) |
| playlist | **`mysli`** (*Other Minds*), na konec — potvrdil uživatel, zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S45, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/186-why-cant-some-people-picture-anything
python tools/odkaz_web.py --repo --jen 186                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=IgCwwcqCcpA --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 186                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
Why Can't Some People Picture Anything?
```

---

## 2. Popis

```
Close your eyes and picture an apple. Most people see something, faint or vivid. Some people see nothing at all, and many of them only find out as adults that everyone else does. It's called aphantasia.

For more than a century, the only evidence was what people said about their own minds. This video follows how researchers learned to test the mind's eye without asking: pupils that react to imagined light, a trick with both eyes, and brain scans that look for the picture itself. Then it looks at what people without a mind's eye can still do, what changes in their memories and their fear, and what all of that says about imagining.

Sources: Galton, Statistics of Mental Imagery, Mind (1880); Zeman et al., Loss of imagery phenomenology with intact visuo-spatial task performance, Neuropsychologia (2010); Zeman, Dewar & Della Sala, Lives without imagery, Cortex (2015); Keogh & Pearson, The blind mind, Cortex (2018); Zeman et al., Phantasia, Cortex (2020); Dawes et al., Scientific Reports (2020); Wicken, Keogh & Pearson, Proceedings of the Royal Society B (2021); Kay, Keogh, Andrillon & Pearson, eLife (2022); Chang et al., Imageless imagery in aphantasia revealed by early visual cortex decoding, Current Biology (2025); Liu et al., Cortex (2025).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-cant-some-people-picture-anything/

CHAPTERS
00:00 Picture an apple
00:42 A hundred breakfast tables
01:13 The pupil test
02:36 A trick with both eyes
03:06 Inside the brain
04:17 Doing it without pictures
05:13 Two kinds of remembering
05:52 Frightening stories
06:23 What is imagining?
06:55 Thirty years without noticing

IMAGE CREDITS
Ed Catmull at Web Summit 2015 — Web Summit, CC BY 2.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by/2.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Jediný `CC BY*` snímek je S32 (Catmull, Web Summit, CC BY 2.0);
> Galton (S06) je public domain. Ilustrace S38 (`art/S38-cteni.png`) není archivní snímek
> a atribuci nepotřebuje (původ v `art/PUVOD.md`).
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 186` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S06, S09, S18, S22, S29, S34, S38, S41, S44 (`work/timing.json`,
> zaokrouhleno dolů), je jich 10, první na 00:00, nejkratší 30 s (S38 → S41).
> Zdroje jen primární (`factcheck.md`); Catmull (BBC 2019) a Ross (Facebook 2016) jsou ve videu
> ilustrace, ne vědecký zdroj, proto v seznamu nejsou (zpětná vazba 0.4).
> Popis neprozrazuje pointu S41–S43 (obraz jako „displej“), jen vyjmenuje cesty, kterými video jde.
> Britský pravopis jako hlas.

---

## 3. Náhled

**Vybráno C1** (2026-12-02): `render/thumbnail.jpg`, červené jablko, levá polovina se rozpadá do teček,
`PICTURE IT` / `SEE ANYTHING?`. Původ, otisky: `thumbnail/PUVOD.md`, koncepty v `thumbnail/PROMPT.md`.
`thumb_check`: jas 48/170, saturace 167/170, kontrast 70/170; ve 150 px čitelné oba nápisy i jablko.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex prošel všech 13 překladů a nálezy jsou zapracované (`notes.md`, „Finále — překlady“).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 41 ze 46 scén je kreslených kódem. Dva archivní snímky upravené jen barevně (S06 Galton, S32 Catmull). Dvě SDXL scény jsou malované ilustrace interiérů (S33 ložnice v noci, S35 pokoj se světlem), bez konkrétních lidí a míst. S38 je plochá ilustrace (ChatGPT, `art/PUVOD.md`), ne fotorealismus. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **7:05** (stopáž 445,0 s; S44 začíná 6:55, S45 je otázka). `zaver_check` hlásil S44 i S45 OK,
horní polovina volná — prvky **nahoru**. Dlaždice: návrh **009 *If Our Brains Could Do
Telepathy*** (stejné publikum, „velké otázky o mozku“), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
aphantasia, why can't some people picture anything, mind's eye, mental imagery, visual imagination,
hyperphantasia, pupil test aphantasia, binocular rivalry, Francis Galton, Blake Ross, Ed Catmull,
imagination explained, memory, brain science, psychology explained, there's more to it
```

---

## 7. Playlist

**`mysli`** (*Other Minds — Aliens, Telepathy and Machines*), na konec (za 022). Potvrdil uživatel,
slug je v `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S45)

Je v `pripnute-komentare.md`:

```
What else might we experience differently without ever realising it?
```
