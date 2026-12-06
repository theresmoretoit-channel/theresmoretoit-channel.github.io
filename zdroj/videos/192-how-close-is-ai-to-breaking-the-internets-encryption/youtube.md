# YouTube — 192 „How Close Is AI to Breaking the Internet's Encryption?“

Stav: **čeká na nahrání.** Master `render/final-en-192.mp4` hotový (2026-12-06, 644,88 s = 10:45),
americká stopa `render/audio-en-US.m4a`. Náhled zatím nevybraný (`thumbnail/` je prázdný).
`script.md` (= `script 0.7.md`), 70 scén. Shorty 01–03 zvlášť (`shorts/192-…/`).

> **Zprávové téma.** Popis stojí na stavu k **6. 12. 2026** (prohlášení z 2. a 5. 12.). Těsně před
> nahráním přeověř S55–S60 (`factcheck.md`): kdyby laboratoře mezitím řekly, o kterou kryptografii jde,
> neplatí S58b a s ním věta „without saying which“ v popisu.

| | |
|---|---|
| ID videa | `jkNyaq2WqW8` |
| master | `render/final-en-192.mp4` (644,88 s, 10:45) |
| náhled | `render/thumbnail.jpg` — C1 (zámek s čárkovanou trhlinou, ENCRYPTION / CRACKED BY AI?) |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` — **až po Codexu nad všemi překlady** |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S65–S66 (od 10:25), prvky **nahoru** (dole je titulek) |
| karty | žádné (`karta` ve storyboardu není) |
| playlist | návrh **`ai`**, za 148 — potvrdí uživatel |
| komentář kanálu | otázka ze S66, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění (pokud ho
nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md`, přegeneruj
> `en-US` přes `us_stopa.py` a pusť znovu animace.

```bash
V=videos/192-how-close-is-ai-to-breaking-the-internets-encryption
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50  až po Codexu
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 192                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
How Close Is AI to Breaking the Internet's Encryption?
```

> Wh-otázka, 54 znaků. Rozhodl uživatel 2026-12-05 (*Can AI break RSA?* je ano/ne otázka).
> Odpověď titul neprozrazuje.

---

## 2. Popis

```
In November 2026, a rumour spread online: one of the big AI labs had quietly broken RSA, one of the oldest locks the internet still uses. On 2 December, the White House, the NSA and CISA said that American AI companies had disclosed discoveries affecting some of the cryptography in use today, without saying which. Earlier, in September, a public factoring record that had stood for six years fell twice in sixteen days, both times with AI. So how close is AI to breaking the internet's encryption?

This video looks at what RSA actually is and why it is built on prime numbers, what the AI behind the 862-bit and 896-bit records actually did, why computing faster runs into a wall, why old 1,024-bit keys are a different story, what a 1977 challenge in Scientific American has to do with it, and what Anthropic and OpenAI said in their joint statement of 5 December 2026. Along the way: quantum computers, and what post-quantum cryptography means.

The video reflects what was public as of 6 December 2026.

Sources: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CHAPTERS
00:00 The rumour
01:03 What RSA actually is
02:35 Six years, then two records
03:32 What the AI actually did
04:35 Why faster hits a wall
05:33 Two catches
07:21 40 quadrillion years
08:19 Back to the rumour
09:38 Quantum computers and new locks
10:11 So how close is it?

IMAGE CREDITS
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímek je jediný: S48 (portrét Rivesta, autor podle Commons on sám, CC BY-SA 4.0).
> Jiné archivní snímky video nemá (2 SDXL ilustrace, zbytek kresba kódem), proto chybí věta
> o public domain.
>
> **Řádek s odkazem na web** doplnil `tools/odkaz_web.py` (jeho `vloz()` a `radek()`), ručně se nepíše.
>
> Kapitoly ze scén S01, S08, S15, S22, S29, S36, S47, S53, S59b, S63 (`work/timing.json`, začátky
> scén včetně `lead_in` 0,15 s, zaokrouhleno dolů). 10 kapitol, první na 00:00, nejkratší 33 s
> (S59b → S63 a S63 → konec). *Two catches* (S36–S46) kryje obě výhrady, staré klíče i „metoda
> se může změnit“; RSA-129 začíná až S47.
>
> **Popis neprozrazuje odpověď** (hrubou silou nemožně daleko, novým nápadem neví nikdo mimo
> laboratoře): „runs into a wall“ ukazuje cestu, ne závěr. Prohlášení z 2. a 5. 12. jsou v popisu
> s datem; věta „as of 6 December 2026“ chrání popis, kdyby se zpráva pohnula.
>
> Zdroje podle `factcheck.md` (primární; DeepMind jen přes Interesting Engineering, jak to má fact
> check). Musk/Fortune a IMF (S33) jsou tam kvůli S02 a S33. Britský pravopis jako hlas.

---

## 3. Náhled

**Vybrán C1** (`thumbnail/thumb-c1-zamek.svg`, kresba kódem). Postup a princip v `docs/thumbnail-styl.md`; po výběru zapsat sem,
do `project.json` (`thumbnail`) a původ do `thumbnail/PUVOD.md`. Nesmí prozradit odpověď
(žádné „BROKEN“ ani „SAFE“).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
**Nahrávají se až po Codexu** nad všemi překlady (sv, es, pt-BR ještě dobíhaly).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 67 ze 70 položek storyboardu je kresleno kódem (15 animací); 2 SDXL (S38 stará krabička v komoře, S46 šifrovací stroj) jsou malované ilustrace podle kotvy stylu, ne fotorealismus. Jediný archivní snímek (S48 Rivest) upravený jen barevně a vsazený do rámu. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **10:25** (stopáž 644,9 s; S65 začíná 10:23, S66 s otázkou do komentářů 10:33). `zaver_check`
hlásí S65 i S66 OK, dole je titulek — prvky **nahoru**. Dlaždice: návrh **148 *What Happens to
Open Source When AI Can Find Every Bug?*** (AI hledá chyby v kódu, tady v matematice — `notes.md`),
druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
RSA encryption, RSA-2048, AI and cryptography, breaking encryption, integer factorisation,
prime numbers, general number field sieve, RSA-129, Ron Rivest, post-quantum cryptography,
quantum computers, Shor's algorithm, Anthropic, OpenAI, Claude, Google DeepMind, cybersecurity,
there's more to it
```

---

## 7. Playlist

Návrh **`ai`** (*AI — Where It Came From and What It's Doing to Us*), na konec za 148. **Do
`playlisty.json` zatím nezapsáno** — potvrdí uživatel.

---

## 8. Komentář kanálu (otázka ze S66)

Do `pripnute-komentare.md` zatím nezapsáno; návrh:

```
If a lab found a way to break the encryption everyone uses, should it publish the method, or keep it secret?
```
