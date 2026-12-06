# YouTube — 191 „What Happens When AI Learns From AI?“

Stav: **naplánováno na 2026-12-07 12:00** (`NtAK2vmnMYQ`) — MP4 ručně ve Studiu; metadata, 13 lokalizací, 15 stop titulků
a playlist `ai` přes API — hotovo. `script.md` (= `script 0.3.md`), 59 scén, 8:54.
Shorty 01–03 zvlášť (`shorts/191-…/`), drafty čekají na poslech.

| | |
|---|---|
| ID videa | `NtAK2vmnMYQ` — https://youtu.be/NtAK2vmnMYQ |
| master | `render/final-en-191.mp4` (.207 2026-12-06, 533,90 s, dekóduje se celý); 11 animací |
| náhled | **A/B/C test** ve Studiu: `render/thumbnail.jpg` (C1 zajíc, hlavní), `thumbnail-b.jpg` (C2 ouroboros), `thumbnail-c.jpg` (C3 roboti); původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (čeština schválena 2026-12-06, ostatní po Codexu) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | od 08:34 (S58–S59), prvky **nahoru** (dole je titulek) |
| karty | žádné |
| playlist | **`ai`**, na konec (za 192) |
| komentář kanálu | otázka ze S59, v `pripnute-komentare.md` |

**Ručně ve Studiu:** A/B/C test náhledu (Test & Compare), závěrečná obrazovka, americká audiostopa,
osvědčení o zproštění (pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> **`nahraj.py` pouštěj se SCHOVANÝM `render/thumbnail.jpg`**, jinak `thumbnails.set` přepíše
> A/B/C test (jako u 109).

```bash
V=videos/191-what-happens-when-ai-learns-from-ai
python tools/odkaz_web.py --repo --jen 191                     #   0  doplní řádek s odkazem na web
mv $V/render/thumbnail.jpg $V/render/thumbnail.jpg.skryto
python tools/nahraj.py $V --k-videu=NtAK2vmnMYQ --bez-titulku  # 50
mv $V/render/thumbnail.jpg.skryto $V/render/thumbnail.jpg
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 191                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-191-what-happens-when-ai-learns-from-ai'
```

---

## 1. Titul

```
What Happens When AI Learns From AI?
```

> Wh-otázka, 36 znaků. Neprozrazuje odpověď (ztráta vzácných věcí, a že to záleží na tom,
> jestli zůstanou lidská data).

---

## 2. Popis

```
Researchers trained a small AI model on text written by another AI model, then did it again, and again. Nine generations later, a paragraph about medieval church towers came out as a list of jackrabbits with coloured tails. Meanwhile, the web is filling up with AI-written text, and that text ends up in the training data for the next models. So what happens when AI learns from AI? Does it slowly forget the world? And if it does, what goes first?

This video follows the mechanism behind what researchers call model collapse, with a few simple simulations: ten thousand words, a bell curve resampled a thousand times, and an average that tells the truth and still misleads. Then it asks whether any of this is happening to the AI we use today: where the claim that ninety per cent of the internet will be AI-generated came from, why Microsoft trained a model on AI-written text on purpose, and what a single change to the training loop does.

Sources: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (2022 and 2024 versions). The simulations are our own.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-happens-when-ai-learns-from-ai/

CHAPTERS
00:00 Church towers and jackrabbits
00:53 What does a model forget first?
01:15 Ten thousand words
02:18 The bell curve
03:03 The average that doesn't move
04:13 Why it's so hard to spot
04:30 Is it actually happening?
05:09 Ninety per cent of everything?
06:10 Training on AI text on purpose
07:19 Replace or keep
08:11 Why the edges matter
```

> **Blok se kopíruje CELÝ.** Archivní snímky video nemá (57 scén kreslených kódem, 2 SDXL), takže
> IMAGE CREDITS odpadá.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 191` — ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S11, S18, S23, S31, S33, S37, S43, S51, S56 (`work/timing.json`,
> zaokrouhleno dolů), 11 kapitol, první na 00:00, nejkratší 17 s (S31 → S33).
> **Popis neprozrazuje odpověď:** „a single change to the training loop“ nejmenuje hromadění dat,
> kapitola je *Replace or keep*. Zdroje podle `factcheck.md` (primární články a data);
> Wikipedie, GPT-3 a Llama 3 (jen podpůrné) ne. Britský pravopis jako hlas.

---

## 3. Náhled

**A/B/C test** — C1 `AI` / `WHY JACKRABBITS?` (hlavní), C2 `AI` / `EATING ITSELF?`, C3 `AI` /
`LEARNING FROM AI?` (ChatGPT podle `thumbnail/PROMPT.md`, původ a otisky v `thumbnail/PUVOD.md`).
Výsledek testu NENÍ měření (`docs/thumbnail-styl.md`).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Všech 12 dalších překladů prošlo Codexem (2026-12-06, `notes.md`).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 57 z 59 scén je kreslených kódem; 2 SDXL (S34, S57) jsou malované ilustrace podle kotvy stylu (*painterly editorial illustration*), ne fotorealismus. Žádné archivní snímky. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **08:34** (stopáž 533,9 s; S58 začíná 8:31, S59 s otázkou do komentářů 8:41). `zaver_check`
hlásí S58 i S59 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **192 *How Close Is AI to
Breaking the Internet's Encryption?*** (týž playlist, vyšla týž den), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
model collapse, AI training data, synthetic data, AI generated content, large language models,
recursive training, AI learning from AI, bell curve, statistics, Phi-4, Europol, dead internet,
machine learning, artificial intelligence, there's more to it
```

---

## 7. Playlist

**`ai`** (*AI — Where It Came From and What It's Doing to Us*), na konec (za 192).

---

## 8. Komentář kanálu (otázka ze S59)

Zapsáno v `pripnute-komentare.md`:

```
Should AI-generated data ever replace human-made data in training? And if so, where would you draw the line?
```
