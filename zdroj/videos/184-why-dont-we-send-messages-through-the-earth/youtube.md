# YouTube — 184 „Why Don't We Send Messages Through the Earth?“

Stav: **připraveno k nahrání.** Draft 2 schválen 2026-12-02, `script 0.6.md` = `script.md`, 70 scén, 10:48.

| | |
|---|---|
| ID videa | `K6Qy6IfvnqU` — https://youtu.be/K6Qy6IfvnqU (nahráno 2026-12-02: metadata, náhled, 13 lokalizací, 15 stop titulků) |
| master | `render/final-en-184.mp4` (herní PC, 647,8 s, 1920×1080, dekódování čisté; S54d s otazníkem) |
| náhled | `render/thumbnail.jpg` — C1 `MESSAGE` / `THROUGH ROCK?`, obálka vystupující ze skály; původ v `thumbnail/PUVOD.md` |
| lokalizace | `youtube-preklady.md`, 13 jazyků |
| titulky | `subtitles/<kód>.srt`, 14 jazyků + `en-US` |
| americká stopa | `render/audio-en-US.m4a`, ručně ve Studiu |
| závěrečná obrazovka | S58–S60 (od 10:19), viz níž |
| karty | **S06 → 166** *Why Do Neutrinos Pass Through Everything?* (00:46, „As we saw in an earlier video“) |
| playlist | **`fyzika`**, na konec (za 178) |
| komentář kanálu | otázka ze S60, v `pripnute-komentare.md` |

**Ručně ve Studiu:** závěrečná obrazovka, karta na 166, americká audiostopa, osvědčení o zproštění
(pokud ho nevyřídil průvodce) a po zveřejnění připnout komentář.

> Kdyby se znovu pouštěl `tts.py`, přepočítej kapitoly tady i v `youtube-preklady.md` a přegeneruj
> `en-US` přes `us_stopa.py`.

```bash
V=videos/184-why-dont-we-send-messages-through-the-earth
python tools/odkaz_web.py --repo --jen 184                     #   0  doplní řádek s odkazem na web
python tools/nahraj.py $V --k-videu=K6Qy6IfvnqU --bez-titulku         # 100
python tools/analytics.py --videa                              #   1  ← nutné
python tools/lokalizace.py $V                                  #  50
python tools/titulky.py $V --smaz-asr                          # 150  ← před titulky
python tools/titulky.py $V                                     # 400×N
python tools/playlisty.py                                      #  50
python tools/komentare.py --jen 184                            #  51  po zveřejnění (vloží i timer)
rm $V/render/draft*.mp4
ssh vrana@192.168.0.207 'rm -rf /home/vrana/temp/render-184-why-dont-we-send-messages-through-the-earth'
```

---

## 1. Titul

```
Why Don't We Send Messages Through the Earth?
```

---

## 2. Popis

```
Send a message from London to Tokyo and it follows the curve of the Earth, through cables under the sea. Straight through the planet, it would arrive eighteen milliseconds sooner. Radio and light can't cross solid rock, but neutrinos can: trillions of them pass through you every second. So why don't we use them?

This video starts with the only time it has actually been done. In 2012, physicists at Fermilab sent a one-word message through 240 metres of rock. Then it looks at what a real link would need: how you aim particles that no magnet can push, how thousands of transmitters would reach the right listener without frequencies to tune to, a proposal to talk to submarines through the whole planet, a detector that shrank from more than 150 tonnes to a few kilograms, and the one energy at which aliens might choose to call us.

Sources: Stancil et al., Demonstration of Communication using Neutrinos, Modern Physics Letters A (2012); Adamson et al., The NuMI Neutrino Beam, Nuclear Instruments and Methods A (2016); Huber, Submarine neutrino communication, Physics Letters B (2010); Freedman, Coherent effects of a weak neutral current, Physical Review D (1974); Akimov et al. (COHERENT), Observation of coherent elastic neutrino-nucleus scattering, Science (2017); Ackermann et al. (CONUS+), Nature (2025); Formaggio & Zeller, From eV to EeV: Neutrino cross sections across energy scales, Reviews of Modern Physics (2012); Learned, Pakvasa & Zee, Galactic Neutrino Communication, Physics Letters B (2009); IceCube Collaboration, Detection of a particle shower at the Glashow resonance with IceCube, Nature (2021).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-dont-we-send-messages-through-the-earth/

CHAPTERS
00:00 London to Tokyo, straight through
00:55 We already did it
01:59 How to aim a neutrino
03:07 Thousands of transmitters?
04:30 The hard half: the receiver
05:36 Three options
05:46 Talking to submarines
06:42 A far better receiver
08:16 Changing the rules
08:52 Traders and aliens
10:13 So why don't we?

IMAGE CREDITS
MINERvA Neutrino Detector 2011 — KeysPhotography.com, CC BY-SA 4.0
Soudan Mine Panorama — McGhiever, CC BY-SA 3.0
Leibstadt Kernkraftwerk Leibstadt AG — PantaRhei, CC BY-SA 4.0
The ICL at Dawn — John Hardin, CC BY 4.0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/4.0
```

> **Blok se kopíruje CELÝ.** Všechny čtyři archivní snímky (S13, S20, S43, S55) jsou `CC BY*`
> a atribuce je povinná; jména a licence z `CREDITS.md` / `sources.json`.
>
> **Řádek s odkazem na web** doplní `python tools/odkaz_web.py --repo --jen 184` (za odstavec
> o titulcích, před kapitoly) — ručně se nepíše.
>
> Kapitoly ze scén S01, S07, S16, S23b, S24, S31, S32, S38, S48, S52, S57 (`work/timing.json`,
> zaokrouhleno dolů), je jich 11, první na 00:00, nejkratší 10 s (S31 → S32, 336,9 → 346,4 s).
> Zdroje z `research.md` a `factcheck.md`, jen primární (Forbes 2012 a tiskovou zprávu Rochesteru
> vynechávám). Popis neprozrazuje závěr S57–S59 (vysílač funguje, chybí přijímač), vyjmenuje cesty,
> kterými video jde, ne kam dojde. Britský pravopis (*metres*, *tonnes*) jako hlas.

---

## 3. Náhled

**Vybráno C1** (2026-12-02): `render/thumbnail.jpg`, bílá obálka procházející tmavou skálou, `MESSAGE` /
`THROUGH ROCK?`. Původ, otisk a měření: `thumbnail/PUVOD.md`, koncepty v `thumbnail/PROMPT.md`.
Neprozrazuje odpověď (chybějící přijímač) a ve 150 px se liší od 166.

---

## 4. Titulky

`subtitles/<kód>.srt` pro 14 jazyků a `en-US`. Jazyk videa **`en-gb`** nastaví `nahraj.py`.
**Nahrávat až po zapracování Codexu** (12 jazyků hotovo 2026-12-02; cs znovu nad script 0.6, viz `notes.md`).

---

## 5. Nastavení

| | |
|---|---|
| kategorie | **Science & Technology** (28) |
| jazyk videa | `en-gb` |
| licence | standardní |
| pro děti | **ne** |
| komentáře | zapnuté |
| **byla použita AI** | **ne** — ale **S50 a S52 ověř okem** (níž). 64 ze 70 scén je kreslených kódem, 4 archivní snímky upravené jen barevně (S13 detektor MINERvA, S20 důl Soudan, S43 elektrárna Leibstadt, S55 laboratoř IceCube). Dvě scény ze SDXL: S50 podzemní hala s řadami čidel (obecná, ne konkrétní detektor), S52 noční Země z oběžné dráhy s vymyšlenou geografií. Hlas syntetický Kokoro `bf_emma`, ne klon; hudba procedurální. |

> **S50 a S52 jsou podle `notes.md` „blíž fotorealismu než obvyklé SDXL scény“.** Pravidlo
> YouTube překlápí odpověď na **ano** u realistického záběru, který divák může považovat za
> skutečný. S52 není skutečné místo (geografie je vymyšlená) a S50 není konkrétní detektor, takže
> odpověď **ne** držím — ale když na diváka působí jako fotka skutečné Země / skutečné haly,
> buď odpověď **ano**, nebo S52 vyměnit za archivní noční Zemi od NASA (PD), jak navrhují notes.
> Rozhoduje uživatel.

### Závěrečná obrazovka

Od **10:19** (stopáž 647,8 s; S58 začíná 10:19, S59 10:26, S60 10:34). `zaver_check` u draftu 1
hlásil S58–S60 OK, prvky **nahoru**. Dlaždice: návrh **166 *Why Do Neutrinos Pass Through
Everything?*** (184 na něj odkazuje v S06), druhá „nejlepší pro diváka“.

---

## 6. Tagy

```
neutrino communication, neutrinos, why don't we send messages through the earth, messages through the earth,
Fermilab, MINERvA, NuMI beam, neutrino beam, submarine communication, coherent neutrino scattering,
COHERENT, CONUS, Glashow resonance, IceCube, high-frequency trading, particle physics,
physics explained, science explained, there's more to it
```

---

## 7. Playlist

**`fyzika`** na konec (za 178). 166 (neutrina) v žádném playlistu není — pokud ho uživatel chce
přidat, patří do `fyzika` hned před 184.

---

## 8. Komentář kanálu (otázka ze S60)

Je v `pripnute-komentare.md`:

```
If we ever learned to catch neutrinos easily, would messages through the planet revolutionise communication, or stay a curiosity?
```
