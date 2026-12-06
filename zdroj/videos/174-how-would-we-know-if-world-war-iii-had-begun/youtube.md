# YouTube — 174 „How Would We Know If World War III Had Already Begun?“

Stav: **naplánováno na zveřejnění 7. 12. 2026 21:00** (posunul uživatel 2026-12-06). Ručně ve Studiu hotovo (uživatel 2026-11-30): zbylých 11 titulkových stop, americká stopa, závěrečná obrazovka, karta, playlist `spolecnost`. Nahráno 2026-11-30 (MP4 ručně ve Studiu). Přes API 2026-11-30: nastavení, popis, tagy, náhled, lokalizace 13, titulky jen `en`, `en-US`, `cs`, `sv` (automatický přepis už nebyl). **Zbylých 11 titulkových stop nahraje uživatel ručně ve Studiu** (šetří kvótu).
Draft 2 schválený (2026-11-30), `script 0.4` + opravy z poslechu; překlady 13 jazyků, Codex zapracován.

| | |
|---|---|
| ID videa | `YOE34DRUrFo` — https://www.youtube.com/watch?v=YOE34DRUrFo (MP4 nahrál uživatel 2026-11-30) |
| master | `render/final-en-174.mp4`, 560,7 s, 1920×1080, dekódování čisté, −14,0 LUFS, 67,2 MB, bez ID scén |
| náhled | `render/thumbnail.jpg` — C1 (zeměkoule s oddělenými ohni, `WORLD WAR III` / `ALREADY BEGUN?`), viz `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků, 1× Codex (zapracováno) |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US`; překlady 1× Codex |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S79–S82 (od 9:00), **horní polovina** (níž) |
| karty | návrh 1: 6:02 → 116 (níž) |
| playlist | **`spolecnost`** (nastavil uživatel ve Studiu 2026-11-30, zapsáno v `playlisty.json`) |
| komentář kanálu | otázka ze S82 (níž) |
| shorty | `shorts/174-…/` zatím nejsou |

**Ručně ve Studiu:** závěrečná obrazovka, karta, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly a čas karty tady i v `youtube-preklady.md`
> a přegeneruj `en-US` přes `us_stopa.py`.

```bash
V=videos/174-how-would-we-know-if-world-war-iii-had-begun
python tools/nahraj.py $V --k-videu=YOE34DRUrFo --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V --id YOE34DRUrFo                        #  50  (--id, dokud není v analytics)
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 174                            #  51  po zveřejnění
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-174-how-would-we-know-if-world-war-iii-had-begun'
```

---

## 1. Titul

```
How Would We Know If World War III Had Already Begun?
```

---

## 2. Popis

```
Ask when World War II began and almost everyone gives the same date: 1 September 1939. But by then China had been fighting Japan for more than two years, and the United States did not enter the war until December 1941. So which date is the real one?

This video looks at how world wars actually begin: why there is no agreed definition of a world war, why Winston Churchill called a war from the 1750s the First World War, how a war between two countries in 1914 reached four continents in about a hundred days, and how the US Navy was fighting German submarines months before America was officially at war. Then it turns to today: weapons and training for Ukraine, North Korean troops in Kursk, sabotage across Europe and Russian drones over Poland.

Sources: ICTY, Prosecutor v. Tadić, decision on jurisdiction (1995); Winston S. Churchill, A History of the English-Speaking Peoples, vol. III, "The First World War"; Naval History and Heritage Command, Dictionary of American Naval Fighting Ships, "Reuben James I"; Franklin D. Roosevelt, fireside chat on the Greer incident, 11 September 1941; IISS, "Russia's Unconventional War on Europe" (November 2026); Arms Control Today, "NATO Downs Russian Drones Over Poland" (October 2025).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/how-would-we-know-if-world-war-iii-had-begun/

CHAPTERS
00:00 When did World War II begin?
01:03 There is no definition of a world war
01:33 Churchill's "First World War"
02:13 1914: from two countries to four continents
03:42 Two wars, one in Asia and one in Europe
04:54 America's undeclared naval war
06:00 Today
07:30 Are we already in World War III?
08:06 What Shanghai couldn't know in 1937

IMAGE CREDITS
Postcard for the assassination of Archduke Franz Ferdinand in Sarajevo — Walter Tausch, CC BY-SA 3.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/3.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** Povinná atribuce jen u S20 (pohlednice, `CC BY-SA 3.0` podle
> `sources.json`); S32, S34, S43 a S47 jsou public domain.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 174` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> **Pointa se neprozrazuje:** popis neříká, že začátek světové války určí až to, co přijde potom
> (S71–S81), ani že Reuben James se „stal“ lodí druhé světové zpětně (S73–S75). Otázka „Are we
> already in World War III?“ je otázka videa (S65), ne odpověď.
>
> Kapitoly ze scén S01, S11, S14, S19, S31, S42, S52, S65, S71 (`work/timing.json`, zaokrouhleno
> dolů), je jich 9, první na 00:00, nejkratší 30 s (S11 → S14). Zdroje z `factcheck.md`.

---

## 3. Náhled

**`render/thumbnail.jpg`**, koncept C1 (zeměkoule s oddělenými ohni), dodal uživatel 2026-11-30.
Původ a kontrola textu v `thumbnail/PUVOD.md`; prompty C1–C3 v `thumbnail/PROMPT.md`.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) — posílá `nahraj.py` napevno |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne**. 78 z 87 scén je kreslených kódem, 5 jsou archivní snímky upravené jen barevně (pohlednice k atentátu v Sarajevu, Mukdenský incident, letecký snímek mostu Marca Pola, Roosevelt podepisuje Lend-Lease, USS Reuben James 1939). S19, S31, S59 a S70 jsou malované ilustrace ze SDXL (obecné středoevropské městečko u řeky, obecný východoasijský přístav 30. let, železniční trať v polích, čítárna knihovny), ne skutečné místo ani událost. Hlas je syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:00** (S79 začíná 8:59, video končí 9:20). `zaver_check` hlásí S79–S82 OK, spodní rohy
jsou pod titulky → **dlaždice i odběr do horní poloviny**. Dlaždice: návrh **116 *Why Does Russia
Keep Choosing Confrontation?*** — navazuje na současnou část videa.

### Karty

| čas | scéna | video |
|---|---|---|
| 6:02 | S53 (plná invaze na Ukrajinu, únor 2022) | 116 *Why Does Russia Keep Choosing Confrontation?* |

---

## 6. Tagy

```
world war 3, world war iii, when did world war 2 start, world war 2, world war 1, start of ww2,
sino-japanese war 1937, mukden incident, phoney war, seven years war, churchill, first world war,
undeclared naval war, uss reuben james, lend-lease, ukraine war, north korean troops kursk,
russian sabotage europe, drones over poland, nato, history, there's more to it
```

---

## 7. Playlist

**`spolecnost`** — nastavil uživatel ve Studiu 2026-11-30; v `playlisty.json` poslední.

---

## 8. Komentář kanálu (otázka ze S82)

```
Fifty years from now, when historians write about this decade, what do you think they'll call it?
```
