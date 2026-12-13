# YouTube — 201 „Why Can Quitting Alcohol Kill You?“

Stav: **master hotový 2026-12-13** (`render/final-en-201.mp4`, .207); 14 jazyků + `en-US` po Codexu, `youtube-preklady.md`. Náhled T1 a playlist `telo` 2026-12-13, MP4 nahrál uživatel (`_-cNtewRex0`).
`script.md` (= `script 0.4.md`), 60 scén, 532,5 s (8:52).

| | |
|---|---|
| ID videa | `_-cNtewRex0` |
| master | `render/final-en-201.mp4` (.207, 1920×1080, 532,6 s, `ffmpeg -f null` čistý) |
| náhled | `render/thumbnail.jpg` — **T1** (sklenice dnem vzhůru), varianta **T, mimo pokus**; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`, speed 0,9652), ručně ve Studiu |
| závěrečná obrazovka | S58–S60 (od 8:23), prvky **nahoru** (`zaver_check` OK) |
| karty | žádné |
| playlist | **`telo`** (potvrdil uživatel 2026-12-13) |
| komentář kanálu | otázka ze S60, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/201-why-can-quitting-alcohol-kill-you
python tools/odkaz_web.py --repo --jen 201                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=_-cNtewRex0 --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 201                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-201-why-can-quitting-alcohol-kill-you'
```

---

## 1. Titul

```
Why Can Quitting Alcohol Kill You?
```

> Wh-otázka, 34 znaků, a zároveň ústřední otázka videa (S05). Odpověď (nebezpečná je adaptace
> mozku, ne odcházející alkohol) přichází po částech: krátce v S06, celá v S41–S44 a S59.

---

## 2. Popis

```
Every January, a lot of people stop drinking for a month. And on the rules page of Dry January there's a warning most of them skip: people who are clinically alcohol dependent can die if they suddenly stop drinking. Quitting heroin is miserable, but on its own it rarely kills. So why is alcohol different?

This video follows what heavy daily drinking does to the brain's brake and accelerator, what happens in the days after the last drink, and why delirium tremens comes just when the worst seems to be over. Then the history: the English doctor who named the disease in 1813 and blamed the drinking, the study from a federal hospital in Kentucky that showed it was the stopping, why heroin's danger runs the other way, and why some hospitals once treated withdrawal with more alcohol.

If you drink heavily every day and get shaky, sweaty or ill without a drink, don't stop suddenly on your own. Get medical help first.

Sources: Alcohol Change UK, Dry January policies; NICE CG100 and CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad and Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-can-quitting-alcohol-kill-you/

CHAPTERS
00:00 The warning on the rules page
00:51 The brake and the accelerator
01:32 What tolerance looks like
01:53 Taking the alcohol away
02:15 The timetable of withdrawal
02:57 Delirium tremens
03:38 1813: a doctor gives it a name
04:27 The proof from Lexington
05:02 What about heroin?
05:52 A brake across the whole brain
06:26 Heroin's danger runs the other way
07:05 Treating withdrawal with alcohol
07:36 Today's treatment
07:54 What this means in practice
08:13 Back to the rules page

All archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Jediný archivní snímek je S31 (nemocnice v Lexingtonu, U.S. Public
> Health Service, public domain), `CC BY*` žádný → stačí věta o public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 201`, ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S12, S14, S16, S21, S25, S31, S35, S41, S45, S50, S53, S55, S57
> (`work/timing.json`, začátky scén, zaokrouhleno dolů). 15 kapitol, první na 00:00, nejkratší
> 18 s (S53 → S55), poslední 39 s do konce.
>
> **Odstavec s radou** (*don't stop suddenly on your own*) je ze S55–S56 a doložený NHS; u videa
> o tom, že přestat může zabít, patří i do popisu, ať ho čte i ten, kdo video nedokouká.
> Popis neprozrazuje mechanismus (adaptace mozku), jen pokládá otázky. Zdroje podle
> `factcheck.md`; Isbell 1955 je uvedený jako zdroj tvrzení, i když byl ověřený přes Martina 2019.
> Autoři a časopisy podle `research.md` (AAFP 2021 = Tiglao, Meisenheimer, Oh; Sattar 2006 v Subst
> Abuse Treat Prev Policy); u Lindblada a Martina jen příjmení, iniciály v podkladech nejsou.

---

## 3. Náhled

**Varianta T, mimo pokus** (rozhodnutí o S/T je odložené). Zapsat do `thumbnail/PUVOD.md` řádkem
`Varianta pokusu: T (mimo pokus, rozhodnutí o S/T odloženo)`. Dva koncepty, vybírá uživatel:

**T1 — prázdná sklenice.** Nadpis `QUITTING ALCOHOL`, otázka `DEADLY?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: an empty pint glass standing
upside down on a dark surface, a last thin trace of golden beer foam
inside, condensation droplets on the glass, sharply lit, high-key,
glossy, filling roughly the middle third of the frame. Nothing else in
the shot — no bottle, no pills, no hands, no people, no logos, no brand.

Top of frame: the words QUITTING ALCOHOL in bold white distressed grunge
capitals, very large, spanning about 80% of the width.

Bottom of frame: the question DEADLY? in bold yellow distressed grunge
capitals, large, spanning about 50% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — kalendář.** Nadpis `DRY JANUARY`, otázka `WHY CAN IT KILL?`.

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one compact group: a white wall calendar page for
January with the first day circled in red, and in front of it a single
glass of golden lager, sharply lit, high-key, glossy, together filling
roughly the middle third of the frame. Nothing else in the shot — no
hands, no people, no pills, no logos, no brand, no readable text on the
calendar except the month name.

Top of frame: the words DRY JANUARY in bold white distressed grunge
capitals, very large, spanning about 80% of the width.

Bottom of frame: the question WHY CAN IT KILL? in bold yellow distressed
grunge capitals, large, spanning about 73% of the width.

High contrast, bright subjects against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> Ani jeden koncept neprozrazuje odpověď (brzda a plyn, adaptace mozku). T1 je jeden předmět
> (princip 1) a otázka je krátká, takže se čte i ve 150 px. T2 má silnější háček (Dry January
> zná hodně lidí a „může zabít“ je paradox), ale jsou to dva předměty a hrozí, že náhled vyzní
> jako „Dry January je nebezpečný“ — video to netvrdí (nebezpečné je jen pro závislé).
> Po dodání: `-strip`, 1280×720, `thumb_check.py`, `thumbnail/PUVOD.md`, pak `thumbnails.set` (50).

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
| **byla použita AI** | **ne.** 55 ze 60 scén je kresleno kódem (20 animací); 4 SDXL scény (S21, S30, S46, S50) jsou malované ilustrace podle kotvy stylu; archivní snímek S31 (public domain) upravený jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **8:23** (stopáž 532,5 s; S58 začíná 8:23, S60 s otázkou do komentářů 8:39). `zaver_check`
hlásí S59 i S60 OK, dole je titulek a závěrečný pult — prvky **nahoru**. Dlaždice: **199 What
Makes Alcohol Different From Cola and Crisps?** a **175 What Does Your Body Actually Do With
Alcohol?** (série o alkoholu), nebo druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
why can quitting alcohol kill you, alcohol withdrawal, delirium tremens, Dry January,
alcohol dependence, GABA, glutamate, tolerance, withdrawal seizures, heroin withdrawal,
locus coeruleus, benzodiazepines, diazepam, Thomas Sutton 1813, Isbell 1955,
Lexington Kentucky, overdose after prison, brain adaptation, science explained,
there's more to it
```

---

## 7. Playlist

**`telo`** (*Your Body, and How Long It Lasts*), potvrdil uživatel 2026-12-13 — za 199, jako zbytek série o alkoholu.

---

## 8. Komentář kanálu (otázka ze S60)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
Should challenges like Dry January warn people more loudly about withdrawal, or would that put off the very people they're trying to help?
```
