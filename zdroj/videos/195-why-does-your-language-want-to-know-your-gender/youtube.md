# YouTube — 195 „Why Does Your Language Want to Know Your Gender?“

Stav: **master hotový** (`render/final-en-195.mp4`, herní PC 2026-12-12, 60 MB, 769,8 s, ověřen `ffmpeg -f null`), **nahráno 2026-12-12, naplánováno na 2026-12-21 21:00** (posunuto 2026-12-14 o den kvůli 204): popis, náhled, lokalizace 13 jazyků, 15 stop titulků, playlisty jazyky + trans. Komentář vloží timer po zveřejnění. `script.md` (= `script 0.5.md`
+ značky hlasů), 72 scén, 769,7 s (12:50).

| | |
|---|---|
| ID videa | `hNdJjEDGSXU` (https://youtu.be/hNdJjEDGSXU) |
| master | `render/final-en-195.mp4` (herní PC, 3× supersampling) |
| náhled | `render/thumbnail.jpg` = **T2 literky 他/她** (vybral uživatel 2026-12-12), varianta T mimo pokus; `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex nad všemi překlady proběhl 2026-12-07 a 12-12) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S66–S67 (od 12:21), prvky **nahoru** (`zaver_check` OK) |
| karty | žádné |
| playlist | **`jazyky`, `trans`** (uživatel 2026-12-12), zapsáno v `playlisty.json` |
| komentář kanálu | otázka ze S67, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/195-why-does-your-language-want-to-know-your-gender
python tools/odkaz_web.py --repo --jen 195                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 195                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-195-*'
```

---

## 1. Titul

```
Why Does Your Language Want to Know Your Gender?
```

> Wh-otázka, 48 znaků, zároveň ústřední otázka videa (S11 = S65). Odpověď („because of history“)
> je až v S65–S66.

---

## 2. Popis

```
In English, "I was tired yesterday" says nothing about you. In Czech, you can't say it without choosing: a man says one thing, a woman another. So why do some languages want to know your gender, and others never ask?

This video looks at where languages actually put gender: in a single pronoun (English), in the nouns (German), only in writing (French and Chinese), in almost every sentence (Czech and Polish), in the word "you" (Hebrew), or nowhere at all (Finnish, Hungarian, Turkish). Along the way: how English lost its grammatical genders, why singular "they" is centuries older than the rule that "he" covers everyone, how the Chinese character for "she" was created about a hundred years ago, what an AI assistant does when Czech grammar makes it pick a gender, and how Swedish got a new pronoun without anybody voting on it.

Sources: A. Siewierska, Gender Distinctions in Independent Personal Pronouns, WALS Online, feature 44A; Oxford English Dictionary and Merriam-Webster on singular "they"; A. Fisher, A New Grammar (1745); Interpretation Act 1850, s. 4; Bavarian state government, decision of 19 March 2024; Le Robert online dictionary, entry "iel" (2021); C. Jortay, Gender as a linguistic battleground, Westminster Contemporary China blog; J. Dukaj, Perfekcyjna niedoskonałość (2004); A. Caliskan et al., Science (2017); Google, Reducing gender bias in Google Translate (2018); Hungarian National Assembly, vote of 19 May 2020; Svenska Akademiens ordlista (2015).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-does-your-language-want-to-know-your-gender/

CHAPTERS
00:00 I was tired yesterday
01:11 Which languages are unusual?
01:43 Three places gender can hide
02:43 English: one small corner
03:38 How English lost its genders
04:12 Older than the rule
04:37 German: the nouns
05:25 French and Chinese: only in writing
06:49 Czech: gender in every sentence
08:23 The AI that has to choose
08:59 Polish and Hebrew
10:03 Languages that never ask
11:14 Language and society
11:40 How Swedish got "hen"
12:09 So why does it want to know?

IMAGE CREDITS
Hungarian Parliament Building, Budapest — Laurens R. Krol, CC BY 4.0
via Wikimedia Commons
The Beowulf manuscript page (British Library, Cotton MS Vitellius A XV) is in the public domain.

VOICE CREDITS
Czech phrases: Piper voice "kasandra", dataset by Ondřej Šimek, CC BY 4.0
French phrases: Piper voice "siwis", SIWIS French Speech Synthesis Database (University of Edinburgh), CC BY 4.0
Licence: creativecommons.org/licenses/by/4.0
```

> **Blok se kopíruje CELÝ.** `CC BY*` podle `sources.json`: jen S61 (Krol, CC BY 4.0); S24 Beowulf
> je public domain. Hlasy Piper s CC BY 4.0 podle karet modelů (`rhasspy/piper-voices`, MODEL_CARD,
> staženo 2026-12-12): kasandra — autor datasetu Ondřej Šimek; siwis — dataset
> `datashare.is.ed.ac.uk/handle/10283/2353`. Ostatní cizí hlasy (jirka, thorsten, kerstin, harri,
> anna) jsou CC0.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 195`, ručně se nepíše.
>
> Kapitoly ze scén S01, S09, S12, S18, S24, S28, S30, S34, S42, S47b, S48, S54, S60, S63, S65
> (`work/timing.json`, začátky scén, zaokrouhleno dolů). 15 kapitol, první na 00:00, nejkratší
> 25 s (S28 → S30), poslední 61 s do konce.
>
> **Popis neprozrazuje odpověď** („because of history“), zmiňuje jen zastávky. Zdroje podle
> `factcheck.md`. Britský pravopis jako hlas.

---

## 3. Náhled

**Varianta T, mimo pokus** (uživatel 2026-12-12: „thumbnail zatím stále tmavý“; 195 je liché,
pokus S/T zůstává odložený). Zapsat do `thumbnail/PUVOD.md` řádkem
`Varianta pokusu: T (mimo pokus, rozhodnutí o S/T odloženo; 195 je liché)`.
Dva koncepty, vybírá uživatel. Otázka nesmí prozradit odpověď (historie) a má nejvýš čtyři slova.

**T1 — formulář se dvěma políčky.** Nadpis `GENDER`, otázka `WHY DOES GRAMMAR ASK?`.
Obraz je metafora S47 („the grammar offers two boxes“).

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, one single subject: a small sheet of white paper,
slightly tilted, with two empty square tick boxes side by side, labelled
only with the letters M and F, and a fountain pen lying diagonally across
the paper, sharply lit, high-key, filling roughly the middle third of the
frame. Nothing else in the shot — no other text on the paper, no hands,
no props, no logos, no pink or blue colours.

Top of frame: the word GENDER in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHY DOES GRAMMAR ASK? in bold yellow
distressed grunge capitals, large, spanning about 73% of the width.

High contrast, bright subject against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

**T2 — sazečské literky 他 a 她.** Nadpis `GENDER`, otázka `WHY DOES GRAMMAR ASK?`.
Obraz je S39 (znak pro „she“ vznikl z „he“ výměnou jedné části).

```
YouTube thumbnail, 16:9, 1920x1080.

Dark, near-black textured background (slate or rough stone), lit from
above. In the centre, side by side as one compact pair: two large antique
wooden printing blocks, each carved with one Chinese character in relief,
the left one 他 and the right one 她, the characters clearly legible and
facing the viewer, sharply lit, high-key, together filling roughly the
middle third of the frame. Nothing else in the shot — no other characters,
no ink, no hands, no props, no logos.

Top of frame: the word GENDER in bold white distressed grunge capitals,
very large, spanning about 80% of the width.

Bottom of frame: the question WHY DOES GRAMMAR ASK? in bold yellow
distressed grunge capitals, large, spanning about 73% of the width.

High contrast, bright subjects against the dark ground. Clean,
uncluttered, readable when scaled down to 150 pixels wide.
```

> **Hlídat u T2:** obrázkové nástroje čínské znaky často zkomolí. Znaky musí být přesně 他 a 她
> (levá část 亻 a 女, pravá 也), jinak náhled tvrdí nesmysl. Ve 150 px ověřit, že je poznat,
> že se liší jen levou částí. T1 je bezpečnější, T2 nápadnější.
>
> Ani jeden obraz neprozrazuje pointu (historie); *M/F* i 他/她 jen ukazují, že se jazyk ptá.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Education** (27) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 67 ze 72 scén je kresleno kódem (15 animací); 3 SDXL scény (S11, S45, S60) jsou malované ilustrace podle kotvy stylu; 2 archivní snímky (Beowulf, maďarský parlament) upravené jen barevně. Hlas syntetický Kokoro `bf_emma`, cizí věty Piper (hlasy z datových sad dobrovolníků, ne klon skutečné osoby bez souhlasu); hudba procedurální. |

### Závěrečná obrazovka

Od **12:30** (stopáž 769,7 s; S66 začíná 12:21, S67 s otázkou do komentářů 12:35). `zaver_check`
hlásí S66 i S67 OK, dole je titulek — prvky **nahoru**. Dlaždice: **048 Why Are Some Languages
Complicated?** (stejné téma, jazyky) nebo druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
grammatical gender, gendered language, pronouns, singular they, non-binary, nonbinary language,
he and she, linguistics, language and gender, Czech grammar, German gender, French inclusive
writing, iel, Chinese 她, Hebrew gender, Finnish hän, Swedish hen, Turkish o, Google Translate
gender bias, WALS, history of English, Old English gender, there's more to it
```

---

## 7. Playlist

**`jazyky`** (*Languages — Why We Speak the Way We Do*) a **`trans`** (*Trans People — The Questions
Behind the Debate*), v obou na konec; rozhodl uživatel 2026-12-12. Zapsáno v `playlisty.json`.

---

## 8. Komentář kanálu (otázka ze S67)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
If you could redesign your native language from scratch, would you keep grammatical gender, or get rid of it entirely?
```
