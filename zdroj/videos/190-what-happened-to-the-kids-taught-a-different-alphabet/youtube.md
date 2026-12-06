# YouTube — 190 „What Happened to the Kids Taught a Different Alphabet?“

Stav: **naplánováno na 2026-12-06 21:00** (`KaAW8lfoEiU`) — metadata, náhled C1, 13 lokalizací, 15 stop titulků (API 2026-12-06). Komentář vloží `yt-komentare.timer` po vydání, připnout ručně. `script.md` (= `script 0.7.md`), 65 scén, 9:50.
Shorty 01–03 zvlášť (`shorts/190-…/`): vybráno C, A, B (`navrhy.md`).

| | |
|---|---|
| ID videa | `KaAW8lfoEiU` — https://youtu.be/KaAW8lfoEiU |
| master | `render/final-en-190.mp4` (herní PC 2026-12-06); 25 animací |
| náhled | `render/thumbnail.jpg` — C1 `1963` / `CAN YOU READ IT?`, kreslený kódem (`thumbnail/gen.py`) |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`, všechny po Codexu |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S64–S65 (od 9:31), prvky **nahoru** (dole je titulek) |
| karty | žádné |
| playlist | **`jazyky`**, za 106 — potvrdil uživatel, vloženo |
| komentář kanálu | otázka ze S65, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/190-what-happened-to-the-kids-taught-a-different-alphabet
python tools/odkaz_web.py --repo --jen 190                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=KaAW8lfoEiU --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 190                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-190*'
```

---

## 1. Titul

```
What Happened to the Kids Taught a Different Alphabet?
```

> Wh-otázka, 54 znaků, navrhl uživatel. Odpověď (do dospělosti je nikdo nesledoval) titul neprozrazuje.

---

## 2. Popis

```
In 1961, schools in England started teaching five-year-olds to read in a new alphabet: forty-four characters, one for every sound, some of them two familiar letters joined into one. Hundreds of thousands of British children, maybe a million, learnt to read this way, and then had to switch to the alphabet everyone else uses. The research said they were doing fine. Many of them say it's the reason they still can't spell. So what actually happened to them?

This video looks at why English spelling is so hard to fix, how President Theodore Roosevelt tried to simplify three hundred words in 1906 and why he gave up, how George Bernard Shaw left his fortune to a brand new alphabet, the one family name that connects all three stories, and what really went on when the children had to switch.

Sources: Congressional Record, House of Representatives, 12–13 December 1906; Androcles and the Lion, Shaw Alphabet Edition (1962); Hansard, 1957–1981; J. Downing, The i.t.a. Reading Experiment, The Reading Teacher (1964); J. Downing and W. Latham, British Journal of Educational Psychology (1969); V. Southgate, An Independent Evaluation of i.t.a. (1970); A Language for Life, the Bullock Report (HMSO, 1975); University of Bath, Pitman Collection; BBC News (2001).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-happened-to-the-kids-taught-a-different-alphabet/

CHAPTERS
00:00 A page from 1963
00:38 The study and the memories
01:17 Forty sounds, twenty-six letters
01:44 Roosevelt's three hundred words
02:56 Shaw's alphabet
04:02 An alphabet for beginners
05:01 One family name
05:49 How far it spread
06:17 The switch
07:36 How it faded
08:11 The research or the memories?
09:09 Growing up

IMAGE CREDITS
All archive images are in the public domain, via Wikimedia Commons.
i.t.a. letterforms traced from a public-domain chart by AnonMoos, via Wikimedia Commons.
```

> **Blok se kopíruje CELÝ.** Všechny čtyři archivní snímky (S15 Roosevelt, S17 karikatura Collier's,
> S22 Shaw, S37 Pitmanova fonotypie) jsou public domain, `CC BY*` žádný; tabulka i.t.a. (`art/PUVOD.md`)
> taky PD, řádek o ní je zdvořilost, ne povinnost.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 190` — ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S11, S14, S22, S29, S35, S41, S44, S53, S56, S61 (`work/timing.json`
> po opravě S19, zaokrouhleno dolů), 12 kapitol, první na 00:00, nejkratší 27 s (S11 → S14).
> **Popis ani kapitoly neprozrazují pointu** (do dospělosti to nikdo nezměřil): poslední kapitola je
> *Growing up*, ne *Nobody measured*. „Why he gave up“ je doložené (dopis Matthewsovi 16. 12. 1906).
> „Some of them two familiar letters joined into one“ = S32 (*most of the new ones*). Britský pravopis jako hlas.

---

## 3. Náhled

**C1** `1963` / `CAN YOU READ IT?` — textová část stránky ze S02 se skutečnými znaky i.t.a., nová písmena
oranžově (`thumbnail/gen.py`, pozadí `thumbnail/pozadi-stranka.png`). Háček S01 (*Try reading it.*).
Zamítnuto C2 `SPELLING` / `RUINED BY THIS?` (uživatel: „RUINED“ podsouvá závěr, který video nedělá)
a C3 `44 LETTERS` / `WHAT HAPPENED TO THE KIDS?`. Jas 104, kontrast 103 (horní pásmo kanálu).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Všech 12 dalších překladů prošlo Codexem 2026-12-06, čeština schválená s draftem.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Education** (27) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 59 z 65 scén je kreslených kódem; 2 SDXL (S30, S53) jsou malované ilustrace podle kotvy stylu (rozpité okraje, ne fotorealismus). Čtyři archivní snímky upravené jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:31** (stopáž 590,2 s; S64 začíná 9:26, S65 s otázkou do komentářů 9:38). `zaver_check`
hlásí S64 i S65 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **106 *Why Does English
Need "Do"?*** (týž jazyk, týž playlist), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
Initial Teaching Alphabet, i.t.a., English spelling, spelling reform, simplified spelling,
learning to read, phonics, Theodore Roosevelt, Simplified Spelling Board, George Bernard Shaw,
Shavian alphabet, James Pitman, Isaac Pitman, British education history, 1960s schools,
there's more to it
```

---

## 7. Playlist

**`jazyky`** (*Languages — Why We Speak the Way We Do*), na konec (za 106). Potvrdil uživatel 2026-12-06, zapsáno a vloženo.

---

## 8. Komentář kanálu (otázka ze S65)

```
Have you ever come across a different alphabet for English? And do you think English spelling will ever be reformed?
```
