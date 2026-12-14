# YouTube — 203 „What Would It Take to Ban Alcohol?“

Stav: **nahráno 2026-12-13** (`u3TJNzKWueA`): MP4 ručně, přes API metadata, náhled T1, lokalizace 13 jazyků, 15 titulkových stop, ASR nebyl, playlisty `spolecnost` a `telo`. Draft smazán. **Naplánováno na 20. 12. 2026 21:00 SEČ** (posunuto 2026-12-14 o den kvůli 204) (pátý z alkoholové řady 175–194–199–201–203; 195, 196 a 200 posunuty o den).
`script.md` (= `script 0.5.md`), 67 scén, 581,6 s (9:42).

| | |
|---|---|
| ID videa | `u3TJNzKWueA` |
| master | `render/final-en-203.mp4` |
| náhled | `render/thumbnail.jpg` — **T1** (láhev whisky v řetězech), varianta **T, mimo pokus**; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a` (`af_heart`, speed 0,935), ručně ve Studiu |
| závěrečná obrazovka | S66–S68 (od 9:22), prvky **nahoru** (`zaver_check` OK) |
| karty | žádné (scénář na jiné video neodkazuje) |
| playlist | **`spolecnost`** + **`telo`** (potvrdil uživatel 2026-12-13) |
| komentář kanálu | otázka ze S68, viz bod 8 |

**Ručně ve Studiu:** závěrečná obrazovka, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/203-what-would-it-take-to-ban-alcohol
python tools/odkaz_web.py --repo --jen 203                     #   0  řádek s odkazem na web
python tools/nahraj.py $V --k-videu=u3TJNzKWueA --bez-titulku  # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50 za playlist
python tools/komentare.py --jen 203                            #  51  po zveřejnění
rm $V/render/draft*.mp4
```

---

## 1. Titul

```
What Would It Take to Ban Alcohol?
```

> Wh-otázka, 34 znaků, potvrdil uživatel 2026-12-13. Je to ústřední otázka videa (S09) a zazní
> znovu v S66, kde video odpovídá. Odpověď (nejdřív generace, která nezačne, zákon až potom)
> titul neprozradí.

---

## 2. Popis

```
In 1985, the Soviet Union decided its people were drinking far too much, and did something about it. Over the next few years, by later estimates, more than a million deaths simply didn't happen. Three years later, the campaign was dropped. Countries have tried to stop people drinking again and again, and almost every time, they gave up. So what would it actually take to ban alcohol? And could it ever really happen?

This video follows the bans that came and went: Gorbachev's campaign, the Russian Empire's vodka ban of 1914, American Prohibition, Iceland's ban on strong beer, which lasted until 1989, Sweden's 1922 vote and the Indian state of Bihar. Then it turns to tobacco: in Britain, smoking fell from nearly half of adults to fewer than one in ten, and under a new UK law, nobody born in 2009 or later will ever be legally sold cigarettes. Finally, it puts alcohol through the same test, and looks at what may already be changing without any ban.

Sources: J. Bhattacharya, C. Gathmann and G. Miller, American Economic Journal: Applied Economics (2013); A. Nemtsov, Addiction (2002); D. A. Leon et al., The Lancet (1997); J. A. Miron and J. Zwiebel, American Economic Review (1991); US Commissioner of Internal Revenue, Annual Report (1913); Statistics Sweden (SCB); R. Doll and A. B. Hill, BMJ (1950); T. Hirayama, BMJ (1981); IARC Monographs, vol. 44 (1988); P. Buykx et al., BMC Public Health (2016); A. B. Seidenberg et al., Cancer Epidemiology, Biomarkers & Prevention (2022); Martinez-Matyszczyk, Cook and Kerr, Journal of Studies on Alcohol and Drugs (2026); ONS, Adult smoking habits in the UK (2025); NHS Digital, Health Survey for England (2022); HMRC, Alcohol and Tobacco Bulletins; Tobacco and Vapes Act 2026; Monitoring the Future, University of Michigan; Gallup (2026); WHO Regional Office for Europe (2019); G. M. A. Wyper et al., The Lancet (2023).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/what-would-it-take-to-ban-alcohol/

CHAPTERS
00:00 A policy that saved lives
00:39 Why do countries keep giving up?
01:02 Gorbachev's campaign
01:33 Moonshine, sugar and window cleaner
02:12 1914: Russia bans vodka
02:28 American Prohibition
03:05 Iceland, Spain and fish
03:25 Sweden's 1922 vote
03:37 Bihar
03:52 The same three walls
04:13 How smoking fell
04:30 A generation that can never buy cigarettes
05:08 Proof wasn't enough
05:26 Smoke that harms others
06:05 Alcohol through the same test
07:42 Is a ban hopeless?
08:11 Something may already be starting
08:52 Russia: less drinking, no ban
09:13 So what would it take?

IMAGE CREDITS
Bhutan gate Phuentsholing during LGFC - Bhutan 2019 (10) — Vinayaraj, CC BY-SA 4.0
via Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
All other archive images are in the public domain.
```

> **Blok se kopíruje CELÝ.** `CC BY*` snímek podle `sources.json` je jen S39 (Vinayaraj,
> CC BY-SA 4.0); S10 (Gorbačov, Reagan White House Photographs) je public domain.
>
> **Řádek s odkazem na web** doplní `tools/odkaz_web.py --repo --jen 203`, ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S10, S14, S20, S22, S26, S28, S30, S32, S34, S37, S41, S43, S47, S56,
> S59, S63, S66 (`work/timing.json`, začátky scén, zaokrouhleno dolů). 19 kapitol, první na 00:00,
> nejkratší 12 s (S28 → S30), poslední 28 s do konce.
>
> Popis drží výhrady scénáře: milion úmrtí „by later estimates“ (S02); zákon v UK trestá **prodej**,
> proto „will never be legally sold“ (fact check S37), ne „never allowed to buy“. Kapitola 04:30
> „can never buy“ je zkratka v mezích S40 („never be allowed to start“). Zdroje podle `factcheck.md`;
> IARC sv. 44 a HSE 2022 čteny jen sekundárně, uvedené jako zdroj tvrzení.

---

## 3. Náhled

**T1 — láhev whisky v řetězech se zámkem.** Nadpis `ALCOHOL`, otázka `WHAT WOULD IT TAKE?`.
Varianta **T, mimo pokus**; dodaný obrázek, úpravy a měření v `thumbnail/PUVOD.md`. Zadání ke všem
třem konceptům (T1–T3) je v `notes.md`, „Náhled — koncepty T“. Nahrává se `thumbnails.set` (50)
v rámci `nahraj.py --k-videu`.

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
| **byla použita AI** | **ne.** 62 z 67 scén je kresleno kódem; 3 SDXL scény (S14, S34, S59) jsou malované ilustrace podle kotvy stylu; 2 archivní snímky (S10, S39) upravené jen barevně. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

### Závěrečná obrazovka

Od **9:22** (stopáž 581,6 s; S66 začíná 9:13, S67 9:22, S68 s otázkou do komentářů 9:29).
`zaver_check` hlásí S66–S68 OK, dole je titulek, takže prvky **nahoru**. Dlaždice: **201 Why Can
Quitting Alcohol Kill You?** (táž série o alkoholu), nebo „nejlepší pro diváka“.

### Karty

Žádné. Scénář na jiné video kanálu neodkazuje a storyboard klíč `karta` nemá.

---

## 6. Tagy

```
what would it take to ban alcohol, alcohol prohibition, ban alcohol, Prohibition 1920,
Gorbachev anti-alcohol campaign, Soviet Union 1985, Russian vodka ban 1914, Iceland beer ban 1989,
Sweden 1922 referendum, Bihar prohibition, tobacco, smokefree generation, Tobacco and Vapes Act,
alcohol and cancer, alcohol tax, minimum unit pricing, young people drinking less, Gallup,
science explained, there's more to it
```

---

## 7. Playlist

**`spolecnost`** (*How Society Actually Runs*) a **`telo`** (*Your Body, and How Long It Lasts*):
potvrdil uživatel 2026-12-13. Jádro videa je politika (zákazy, daně, zákon o tabáku), takže hlavní je
`spolecnost`; `telo` by ho přidalo k sérii o alkoholu (199, 201). `Témata.fods` má
`společnost?, tělo?`.

---

## 8. Komentář kanálu (otázka ze S68)

Zapsáno do `pripnute-komentare.md`, vloží `komentare.py` až po zveřejnění; připnout ručně:

```
If a law said that nobody born after today could ever buy alcohol, would you vote for it? And why?
```
