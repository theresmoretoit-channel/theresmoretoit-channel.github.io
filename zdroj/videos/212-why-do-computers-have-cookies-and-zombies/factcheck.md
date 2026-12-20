# Fact check — 212 Why Do Computers Have Cookies and Zombies?

Ověřeno 2026-12-17 nad `script 0.1.md`, čísla scén odpovídají `script 0.5.md`.

**Zdroje:**

- Brad Templeton, *Origin of the term “spam” to mean net abuse*: <https://www.templetons.com/brad/spamterm.html>
- Wikipedia, *Spam (Monty Python sketch)*; *Firewall (computing)*; *Superuser*; *Orphan process*; *Nibble*; *Byte* (cituje Buchholze doslova)
- Netscape, *Persistent Client State HTTP Cookies* (kopie 1996 a 1997):
  <https://web.archive.org/web/19961027104920/http://www.netscape.com/newsref/std/cookie_spec.html>
- Lou Montulli, *The reasoning behind Web Cookies* (2013): <https://montulli.blogspot.com/2013/05/the-reasoning-behind-web-cookies.html>
- Steven Johnson, *The Magic Cookie*: <https://hiddenheroes.netguru.com/lou-montulli>
- Taipei Times 6. 9. 2001: <https://www.taipeitimes.com/News/worldbiz/archives/2001/09/06/0000101872>
- Unix V7, `fseek(3S)`: <https://www.tuhs.org/cgi-bin/utree.pl?file=V7/usr/man/man3/fseek.3s>
- Unix V5 (červen 1974), `proc.h`: <https://www.tuhs.org/cgi-bin/utree.pl?file=V5/usr/sys/proc.h>
- Blaauw, Brooks, Buchholz, *Planning a Computer System*, 1962, s. 39–40
- Harvard Gazette 4/2014, *A giant in computing history*; ADS-L 12/2024 (Ben Zimmer o slově *patch*)
- Louis Pouzin, *The Origin of the Shell*: <https://multicians.org/shell.html>
- D. Ritchie, *The Evolution of the Unix Time-sharing System*, 1984
- `ps(1)`: <https://man7.org/linux/man-pages/man1/ps.1.html>

---

| scéna | tvrzení | ověření |
|---|---|---|
| S09 | prosinec 1970, britská televize | 15. 12. 1970, řada 2, díl 12. **OK** |
| S10 | zákazníci spuštění na drátech | *„lowered by wires into a greasy-spoon café“*. **OK** |
| S11 | položky jídelníčku | doslova 3., 4. a 6. položka menu ve správném pořadí (viz nezávislý průchod). **OK** |
| S13 | Vikingové přehluší rozhovor | *„drowns out all conversations with a song“*. **OK** |
| S14 | ~3,5 min, přes 100× | Wikipedie bez zdroje; neplatilo, scéna má asi 2:40; opraveno v 0.5 (viz nezávislý průchod) |
| S15–S17 | 80. léta, textové hry (MUD), zaplavení chatu | Templeton: konec 80. let, komunita MUD. Že se tak říkalo přímo podle skeče, je jeho závěr; první použití není známé, scénář nikoho nejmenuje. **OK** |
| S18 | 1993, 200 zpráv, jedna skupina | Depew, ARMM, 31. 3. 1993, `news.admin.policy`. **OK** |
| S19 | 1994, dva právníci, tisíce skupin | Canter & Siegel, 12. 4. 1994, *„several thousand such newsgroups, and each one got the ad“*. **OK** |
| S23–S26 | web bez paměti, košík, 1994, Netscape | Montulli a Johnson: košík byl konkrétní zadání. **OK** |
| S28 | „magic cookie“ z vysokoškolského kurzu | Montulli: *„from an operating systems course from college“*. **OK** |
| S29 | původ „magic cookie“ se neví | doloženo 1979 v manuálu Unixu V7, bez vysvětlení. **OK** |
| S29 | slovo se mu líbilo, napadlo ho první | *„I liked the term ‘cookies’ for aesthetic reasons. Cookies was the first thing I came up with and the name stuck.“* **OK** |
| S33–S35 | Buchholz, IBM, 1956, *bite* → *byte* | kniha 1962: *„coined from bite, but respelled to avoid accidental mutation to bit“*; nejstarší doklad 11. 6. 1956. Nárok vznáší i L. Dooley (MIT, 1956/57). **OK** |
| S36 | nibble = půl bajtu | 4 bity. Autorství (Benson 1958) je jen vzpomínka, ve scénáři není. **OK** |
| S39 | Mark I, 1944, děrná páska | **OK** |
| S41–S43 | fyzické záplaty, pásky se dochovaly | Harvard Gazette (kurátor: *„there's patches on it“*); snímek pásky na Commons. **Že z nich pochází slovo, je sporné** (Zimmer: nejspíš lidová etymologie; doklad 1954 záplatu na pásce nezmiňuje) → S43 to říká nahlas |
| S44 | zeď mezi budovami | *„a wall to confine a fire within a line of adjacent buildings“*. **OK** |
| S47 | obě slova v jedné scéně WarGames, 1983 | přepis titulků a nezávislé zvukové ukázky (movie-sounds.org: *„Through the back door? We took it out.“* … *„We keep hitting a damn firewall“*). Přesné znění se liší, proto scénář necituje. Že film slovo zavedl, netvrdíme. **OK** |
| S49 | Unix v Macích, Androidu, na serverech | macOS je certifikovaný Unix, Android a servery mají linuxové jádro → proto „its ideas“. **OK** |
| S53–S54 | shell je obyčejný program, čte příkazy a spouští programy | Ritchie 1984: *„implementation of the shell as a user-level program“*; slovo dal Pouzin kolem 1965 (ve scénáři už není). **OK** |
| S55 | kernel = semínko, „little corn“ | staroangl. *cyrnel*, zdrobnělina od *corn*. Kdo slovo přenesl na systém, nedohledáno a netvrdíme. **OK** |
| S57–S60 | fork, rodič, potomek, `wait` | Ritchie 1984. Obraz rozcestí je výklad slova, ne doložený úmysl autora. **OK** |
| S61–S62 | sirotka obvykle adoptuje první program, který systém spustil | init (proces 1); na Linuxu někdy „subreaper“ → proto *usually*. Na Linuxu z něj nepocházejí jaderná vlákna, proto už scénář netvrdí, že z něj vzešly všechny ostatní. **OK** |
| S63–S66 | zombie | skončený proces, zbývá záznam, dokud rodič nepřečte výsledek. **OK** |
| S67 | zkráceně v kódu z roku 1974 | V5 `proc.h`: `#define SZOMB 5`. **OK** |
| S68 | `kill` na zombie nefunguje | **OK** |
| S69 | zmizí, když rodič zprávu přečte | zmizí i tehdy, když skončí rodič (převezme ji init); obraz to nemá vylučovat. **OK** |
| S72 | *defunct process*, *unsolicited bulk email* | `ps` vypisuje `<defunct>`, *„so-called zombies“*; UBE je zavedený termín. **OK** |
| S73 | *persistent client state object* | Taipei Times 2001; název specifikace *Persistent Client State HTTP Cookies*. **OK** |
| S71 | „more official name“ | nejde o úřední názvy, ale o termíny, kterými se věc popisuje v dokumentaci; proto *more official*. **OK** |
| S76 | citát | doslova ve specifikaci, v obou archivních kopiích: *„The state object is called a cookie, for no compelling reason.“* **OK** |
| S78 | zapamatují se zábavná jména | postřeh, ne nález → *„often“* |

S11 porovnáno s vysílanou verzí 2026-12-20, viz níž. Do obrazu **nedávat záběry skeče ani WarGames**
(autorská práva) ani plechovku s logem SPAM, kreslíme vlastní.

## Nezávislý průchod celého videa (2026-12-20, nad scénářem v draftu 2)

**Všech šest návrhů z tabulky je zapracovaných ve scénáři 0.5 a v draftu 3.** Agent tenhle soubor neviděl, dokud neměl vlastní závěry. Jména, roky a citáty potvrdil. Nálezy u S11, S14, S17, S67 a S71
jsou ověřené přímo ve zdrojích; délku skeče agent změřil na záznamu a kontrola podle časů titulků dala totéž.

| scéna | co je špatně | zdroj | návrh |
|---|---|---|---|
| **S14** | **CHYBA:** „three and a half minutes“. Kavárna trvá 27:06–29:47, tedy ~2:40; 3:24 až se závěrečnými titulky. Počet slova: 94 v titulcích z Blu-ray, 107 v tištěném scénáři (zpěv zkrácený „etc.“) | titulky vysílané verze; scénář <http://www.ibras.dk/montypython/episode25.htm> | „In under three minutes, / you hear the word spam / about a hundred times.“ + stopky a počitadlo v obraze |
| **S71** | „every one“: S70 ukazuje i fork a zombie, a norma POSIX definuje „Zombie Process“ i `fork()` přímo těmi jmény | <https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap03.html> | „Because many of these things / have a more official name too.“ |
| S21 | „isn't named after the meat“ doslova neplatí, řetěz je maso → skeč → síť | Templeton: „the term, born of canned ham“ | „So it's not really about the meat. / It's about the Vikings.“ + z obrazu pryč křížek na čáře od plechovky |
| S63 | „sometimes“ je obráceně: že potomek skončí první, je běžný průběh (S60: rodič na něj čeká) | wait(2) | „But usually it's the other way round.“ |
| S15 | Templeton říká „late 1980s“, nejstarší datované doklady jsou z 1990 | Templeton; rec.games.mud 1990 | „Now jump to the late 1980s.“ + štítek v obraze |
| S13 | Vikingové jsou všichni hosté, ne jeden stůl | „All the customers are Vikings“ | „the Vikings start singing.“ |

**Beze změny:** S44 (firewall bývá i uvnitř budovy; věta platí), S67 (`SZOMB 5` je už v kódu „nsys“, datovaném agentem 31. 8. 1973; „from 1974“ zůstává pravda).

**S11:** *„Egg and Spam. Egg, bacon and Spam. Egg, bacon, sausage and Spam. Spam, bacon, sausage and Spam.“* Náš výběr sedí.
Menu ale začíná dvěma jídly bez spamu, scénář netvrdí, že cituje celé.

**Rohaté helmy (S03, S08, S13, S17, S21):** ve skeči je Vikingové opravdu mají, ověřeno na snímcích ze záznamu (27:14, 28:10, 28:17, 28:50),
stejně jako nástěnnou tabuli s menu (S10). Skuteční Vikingové rohy na helmách nenosili; kdyby se někdo ozval: kreslíme skeč, ne dějiny.

**S16–S17 je silnější, než jsme mysleli:** rec.games.mud, září 1990: *„Spam refers to a Monty Python skit, where vikings sing … scrolling their screen
with lots and lots of lines of "spam spam spam …"“* <https://groups.google.com/g/rec.games.mud/c/fUxvPNpEZEA>

**Námitky do komentářů:**
- *„Spam je podle masa hozeného do ventilátoru.“* Podobný výklad padl už v tom vlákně z roku 1990 a hned ho opravili na Monty Python.
- *„Byte vymyslel Dooley.“* Jeho pozdější vzpomínka; Buchholz má zápis z června 1956.
- *„Patch je z Mark I, říká to i Harvard.“* Doložit se to nedá, proto S43.
- *„Shell ani fork nevymyslel Unix.“* Pravda (Pouzin, Conway), scénář mluví o slovníku Unixu, ne o autorství.
- *„Zombie zmizí i smrtí rodiče.“* Ano, převezme ji init a zprávu přečte on.

**Neověřeno:** WarGames jen podle přepisu, ne poslechem; skeny Buchholzových zápisů.
