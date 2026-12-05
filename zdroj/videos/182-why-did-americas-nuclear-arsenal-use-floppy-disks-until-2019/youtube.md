# YouTube — 182 „Why Did America's Nuclear Arsenal Use Floppy Disks Until 2019?“

Stav: **podklady napsané 2026-12-04, nic nenahráno.** `script 0.6.md` = `script.md`, 73 scén, 9:51
(`work/timing.json`, total 590,99 s). Překlady 13 jazyků po Codexu hotové, 14 SRT vygenerovaných.
**Master hotový** (`render/final-en-182.mp4`, 9:51), **náhled C1** (`render/thumbnail.jpg`).

| | |
|---|---|
| ID videa | — (MP4 ještě není nahrané) |
| master | `render/final-en-182.mp4` — **zatím neexistuje**, na disku je jen `draft-en.mp4` |
| náhled | `render/thumbnail.jpg` — koncept **C1** (vybral uživatel 2026-12-04) |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` (Codex na všech 13 přeložených) |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S72–S73 (od 9:31), prvky **nahoru** |
| karty | žádné — scénář na jiné video neodkazuje |
| playlist | **`legacy`** (vybral uživatel 2026-12-04), v `playlisty.json` za 173 |
| komentář kanálu | otázka ze S73, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/182-why-did-americas-nuclear-arsenal-use-floppy-disks-until-2019
python tools/nahraj.py $V --k-videu=<ID> --bez-titulku         # 100 (bez náhledu projde)
# (odkaz_web.py --repo už proběhl, řádek s webem je v obou souborech)
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50  (napřed dopsat do playlisty.json)
python tools/komentare.py --jen 182                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-182-why-did-americas-nuclear-arsenal-use-floppy-disks-until-2019'
```

---

## 1. Titul

```
Why Did America's Nuclear Arsenal Use Floppy Disks Until 2019?
```

> Titul z `project.json` (wh-otázka, 62 znaků). Odpověď (systém, který musí fungovat „vždy
> a nikdy“, považuje staré a ověřené za bezpečnostní prvek) v titulu není.

---

## 2. Popis

```
This is an eight-inch floppy disk. The first ones, which IBM started selling in 1971, held about eighty kilobytes, less than a single small photo on your phone. Until June 2019, disks like this were part of one of the systems that carry an order from the President to America's nuclear forces. When reporters asked why in 2016, the Pentagon's answer was short: it still works.

It sounds like an excuse, but it's most of the answer. The video looks at what the disks actually did (they launched nothing: the system's job was emergency action messages) and why a nuclear command system has to work always and never at the same time. It goes through two incidents in which one small part was decisive: in 2010, a circuit card pushed in an eighth of an inch short left launch crews unable to monitor fifty Minuteman missiles for nearly an hour, and in 1980 a faulty chip made a warning display show submarine missiles launched toward the United States. Then it looks at why every change has to be certified before it goes near nuclear weapons, what it costs to keep old hardware running, the disk swap that came about a year and a half late, and what all this means for Sentinel, the replacement for the missiles themselves.

Sources: GAO-16-468, Federal Agencies Need to Address Aging Legacy Systems (May 2016); GAO-16-696T (May 2016); CBS 60 Minutes, America's Missile Fields (April 2014); Valerie Insinna, C4ISRNet (17 October 2019); NPR (26 May 2016); Senate Armed Services Committee, Recent False Alerts from the Nation's Missile Attack Warning System (1980); T.O. 21M-LGM30F-1-22 (1995); DoD, Nuclear Matters Handbook 2020 [Revised]; Peter Feaver, Guarding the Guardians (1992); DoD (October 2010) and Associated Press (2013) on the F.E. Warren incident; National Security Archive, Electronic Briefing Book No. 371; DoDI 3150.02, DoD Nuclear Weapon Systems Surety Program (2024); AFMAN 91-119; Congressional Research Service, IF11681 (2026); DoD, Sentinel Nunn-McCurdy review (July 2024); Computer History Museum; IBM.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-did-americas-nuclear-arsenal-use-floppy-disks-until-2019/

CHAPTERS
00:00 Floppy disks in a launch centre
01:17 "It still works"
01:39 What the disks didn't do
03:01 Always and never
04:24 Fifty missiles out of contact
05:07 A faulty chip, 1980
05:37 Why not just replace it?
06:25 No IP address
06:47 The cost of keeping it old
07:40 A year and a half late
08:29 Replacing the missiles
09:16 So why floppy disks?

IMAGE CREDITS
IBM Series1 4956 und Arbeitsplatz 04 Btx-Museum — Klaus Nahr, CC BY-SA 2.0
Floppy disk 2009 G1 — George Chernilevsky, public domain
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/2.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Povinná atribuce (`CC BY-SA`) je uvnitř: S05 IBM Series/1 (Klaus Nahr).
> S01 fotka disket (Chernilevsky) je volné dílo, uvedená výslovně; S39 posádka B-52 a S65 Minuteman III
> v sile jsou volná díla bez autora, kryje je poslední věta.
>
> **Řádek s odkazem na web** doplnil `tools/odkaz_web.py` (funkce `repo()`, 2026-12-04) do `youtube.md`
> i všech 13 lokalizací — ručně se nepíše. Pojistka „neuložené změny“ se při tom obešla, protože oba
> soubory byly nové a necommitnuté; po commitu by `--repo --jen 182` už nic neměnil.
>
> Kapitoly ze scén S01, S10, S13, S23, S32, S38, S42, S48, S51, S58, S65, S70 (`work/timing.json`,
> zaokrouhleno dolů), je jich 12, první na 00:00, nejkratší 21,6 s (S48 → S51), poslední 34 s
> do konce (556,8 → 591,0). Hranice sedí na blokových pauzách storyboardu (2,2–3,0 s).
>
> **Co popis záměrně NETVRDÍ** (podle `factcheck.md`): proč se výměna o rok a půl zpozdila (S62:
> veřejně to nikdo nevysvětlil — popis jen říká, že přišla pozdě), ani že systém bez IP adresy nejde
> napadnout (Rossiho citát je postoj provozovatele; kapitola „No IP address“ jen pojmenovává pasáž).
> 46 centů v popisu není (ve scénáři je *reported to cost*). Zdroje podle `factcheck.md` [1]–[19]
> kromě podpůrných NPS, AFGSC a FAS [11]–[13]; MSAR [20] vynechán kvůli délce. Britský pravopis jako hlas.

---

## 3. Náhled

**C1 — vybral uživatel 2026-12-04.** NUCLEAR ARSENAL / UNTIL 2019? nad skutečnou fotkou
disket 8" / 5¼" / 3½" (Commons, George Chernilevsky, public domain; `thumbnail/PUVOD.md`),
vyříznutou na tmavé pozadí. Zdroj `thumbnail/gen.py` → `render/thumb-c1-trojice.jpg` =
`render/thumbnail.jpg`. thumb_check: jas 60,6, kontrast 70,8, saturace 21,6 (pásmo 177 náhledů).
Zamítnuté C2 (kreslený panel s mechanikou) a C3 (samotná osmipalcová disketa).

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
Codex proběhl na všech 13 přeložených jazycích a nálezy jsou zapracované (`notes.md`, „Překlady 13 jazyků“).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne.** 68 ze 73 scén je kreslených kódem (S01 s vloženou skutečnou fotkou disket, volné dílo). Tři archivní snímky (IBM Series/1 v muzeu, posádka B-52, Minuteman III v sile 1989) jsou upravené jen barevně. S32 a S42 jsou SDXL s malířskou kotvou stylu (obecná oplocená plocha na prérii, prázdné pole pod zataženou oblohou), ne fotorealismus a ne konkrétní skutečné místo. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:31** (stopáž 591,0 s; S72 začíná 9:30, S73 je otázka do komentářů). `zaver_check` hlásí
S72–S73 OK (`notes.md`), dole je titulek — prvky **nahoru**. Dlaždice: video z řady „staré a pořád
to jede“ (např. **122** banky a COBOL, **170** pagery), nebo „nejlepší pro diváka“.

---

## 6. Tagy

```
floppy disk, 8-inch floppy disk, US nuclear arsenal, nuclear command and control, SACCS,
Minuteman III, ICBM, launch control centre, IBM Series/1, legacy systems, GAO report,
always-never dilemma, emergency action message, F.E. Warren Air Force Base, 1980 false alarm,
Sentinel ICBM, old technology, science explained, there's more to it
```

---

## 7. Playlist

**`legacy`** — vybral uživatel 2026-12-04 (řada „staré a pořád to jede“: 018, 079, 089, 122,
131, 170, 173). V `playlisty.json` zapsané za 173.

---

## 8. Komentář kanálu (otázka ze S73)

Je v `pripnute-komentare.md`:

```
If a system had to work exactly when ordered, and never by mistake, would you rather trust one that's 50 years old, or one that's brand new?
```
