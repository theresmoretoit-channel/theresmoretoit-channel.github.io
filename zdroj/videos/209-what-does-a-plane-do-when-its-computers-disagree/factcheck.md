# 209 — fact check (scénář 0.3, 2026-12-19)

Stav: ✅ doloženo · ⚠️ doloženo s výhradou

**MH** = ATSB 200503722 (Boeing 777, 2005), **QF** = ATSB AO-2008-070 (A330, 2008), obojí přečteno v PDF
(adresy v `notes.md`). **HB** = G. Bartley, *Boeing B-777: Fly-By-Wire Flight Controls*, The Avionics
Handbook, kap. 11 (`https://helitavia.com/avionics/TheAvionicsHandbook_Cap_11.pdf`).
**PAT** = patent Boeingu US 7,421,320, popis dosavadního stavu (777). **LH** = Lala, Harper 1994, Proc. IEEE.

## S01–S05 — stoupání z Perthu
*Kotva: „showed them something impossible"*
- ✅ 1. 8. 2005; asi 18 min po startu (MH, příloha A, shrnutí). Ukazatel se blížil horní i pádové rychlosti
  zároveň (MH s. 1). „Impossible“: situace „considered not possible“ (MH, analýza).
- ✅ Rychlost 270 → 158 kt, tedy −112 kt; autopilot byl zapnutý, posádka ho odpojila až potom (MH s. 1).

## S06 — pohyby, které nebyly
*Kotva: „was feeling movements"*
- ✅ chybné hodnoty zrychlení ve všech třech osách (MH s. 2). ⚠️ „Wings / engines were fine“: zpráva jinou
  závadu neuvádí, výslovně to nepíše.

## S08–S13 — prostřední hodnota
*Kotva: „takes the one in the middle"*
- ✅ HB 11.6: výška z radiovýškoměrů = prostřední ze tří; každý ze tří hlavních počítačů porovná svůj povel
  s ostatními dvěma a vezme prostřední. Hodnoty 200 a 500 ft jsou náš příklad, průměr 300 sedí.
- Tvrzení je omezené na 777, aby neplatilo obecně (A330 u úhlu náběhu medián nepoužíval, S47).

## S14–S16 — různé procesory, NE různá pravidla
*Kotva: „on three different kinds of processor"*
- ✅ PAT: tři výpočetní větve v každém kanálu mají „dissimilar processors and compilers“. Stejné výpočty:
  HB („simultaneously computing the same control laws“), Flight International 26. 4. 1995.
- Překladače jsou od 0.2 jen tady, ve scénáři se neříkají.
- ✅ LH: původně zamýšlená různost softwaru byla zjednodušená na jediný jazyk Ada se třemi překladači.
- ⚠️ HB zároveň píše „identical computing lanes“: myslí funkci. Typy procesorů se neříkají.

## S17–S18 — zbydou dva a neshodnou se
*Kotva: „throws both of them away"*
- ✅ HB 11.6, výslovně pro radiovýškoměr. Proto věta „with the height above the ground“.

## S22–S28 — zapomenutý senzor
*Kotva: „it never checked that note"*
- ✅ šest akcelerometrů; č. 5 selhal v červnu 2001 a dával vysoké hodnoty, většina poruch dává nulu (MH s. 2).
- ✅ porucha zapsaná v palubním počítači údržby, software ji při startu jednotky nečetl (MH s. 8).
- ✅ létat se s tím smělo (MH s. 7–8). ⚠️ Že jde o poruchu, údržba vědět mohla (hlášení se zapisovalo);
  scénář proto říká jen, že si nikdo nevšiml **chyby v programu**.

## S29–S32 — druhý senzor
*Kotva: „let number five back in"*
- ✅ MH s. 9, pozn. 17: program č. 6 v okamžiku selhání vyřadil a č. 5 chybně pustil zpátky.

## S33–S34 — posádka
*Kotva: „flew back to Perth by hand"*
- ✅ MH s. 1. ⚠️ Zjednodušeno: dva krátké pokusy zapnout autopilota a druhé stoupání o 2 000 ft,
  a automatický tah zůstal připravený, nejsou ve videu.

## S36–S41 — kontrola, kterou tam nechali
*Kotva: „The manufacturer left it in anyway"*
- ✅ MH s. 9 (přidaná kvůli nesmyslným výstupům, testy „could not occur“, výrobce ponechal) a s. 5, pozn. 12
  (srovnání s druhou, nezávislou jednotkou).
- ⚠️ Analýza MH (s. 15) o témže účinku píše „not an intended function“, což se se s. 9 tluče. Držíme se
  popisu na s. 9; „prevented something more severe“ říkají obě místa.

## S42–S48 — A330 a úhel náběhu
*Kotva: „those two can be wrong together"*
- ✅ 7. 10. 2008, 37 000 ft, Indický oceán (QF s. 2–3). Čidlo 1 vlevo, 2 a 3 blízko u sebe vpravo (QF 1.6.4).
- ✅ Medián u většiny údajů ano, u úhlu náběhu ne, kvůli bočnímu skluzu (QF 2.1.5).

## S49 — zkušební let
*Kotva: „rejected"*
- ✅ prosinec 1991, A340: čidla 2 a 3 dočasně chybná, 1 správné, vyřazená byla jednotka 1 (QF 2.5.1).

## S51–S54 — pravidlo 1,2 sekundy
*Kotva: „one point two seconds"*
- ✅ QF 2.1.4–2.1.5 (vyřazení po víc než 1 s, držení poslední hodnoty 1,2 s, pak nový vzorek bez porovnání).

## S55–S57 — pravidlo fungovalo
*Kotva: „almost sixteen years"*
- ✅ A340 certifikovaná v prosinci 1992, nehoda v říjnu 2008. Záznam ukazuje 42 špiček (čte se jen 1× za
  sekundu), skoro všechny program odfiltroval (QF 1.11.4, 5.2.1).

## S58 — odkud známe průběh
*Kotva: „comes from simulations"*
- ✅ zapisovač četl úhel 1× za sekundu, jednotka ho posílala 16× za sekundu, takže průběh špiček z něj určit
  nešel (QF 1.11.4). Simulace výrobce s dvojicí špiček odpovídala zaznamenaným výchylkám (QF 2.2.1).

## S59–S63 — dvě špičky v osudném rozestupu
*Kotva: „and got twenty-six"*
- ✅ skutečný úhel 2,3°, špička 50,6°, průměr 26° (QF 2.2.1).
- ⚠️ Přesné časování špiček je **rekonstrukce výrobce**, ne záznam; ve videu to říká S58.
- ⚠️ „About to stall“: z 10° výchylky daly 4° ochrana proti velkému úhlu náběhu a 6° kompenzace klopení
  vzhůru (QF 2.2.1). Obě reagují na příliš velký úhel; v hlase sloučeno.

## S64–S68 — sklopení
*Kotva: „less than seven hundred feet"*
- ✅ asi 2 s bez odezvy, celkem 690 ft za 23 s; druhé sklopení o 2 min 41 s později, 400 ft (QF 1.1.3–1.1.4).
- ✅ **Proč ty 2 s (S65):** po špičce hodnota v počítačích neklesla hned, ale postupně (omezení rychlosti změny).
  Dokud byla nad prahem, asi 1,8 s, oba ochranné povely platily a páka „would have had no influence on the
  aircraft’s pitch“ (QF 2.2.1). Proto „overruled“ a „that wrong number faded away“.
- ✅ autopilota posádka vypnula už předtím (QF 1.1.2), od 0.3 jen v obraze S65. Zraněno nejméně 110 cestujících a 9 členů posádky,
  těžce 12, nikdo nezemřel (QF 1.2).

## S70–S72 — vlastní kontrola a nižší stupeň
*Kotva: „the halves stopped matching"*
- ✅ rozdíl mezi větvemi COM a MON vyřadil počítače z role a řízení přešlo do „alternate law“ (QF 2.2.2);
  ochrana proti velkému úhlu náběhu tam není, kompenzace klopení zůstává, proto „some of its own protections“.
- ⚠️ Rozešly se proto, že čtou čidla v mírně jiný okamžik, ne proto, že by jedna půlka chybu poznala.
- ✅ 777 má obdobu: normal / secondary / direct (HB 11.7). **Tři různé věci se nepletou:** autopilot (S65),
  počítače řízení (S65) a ochrany (S71).

## S73–S76 — závěr letu a společné zadání
*Kotva: „from the same specification"*
- ✅ Learmonth, nejbližší vhodné letiště (QF, pozn. 17). Jediný známý případ za víc než 28 mil. hodin A330/A340.
- ✅ software obou větví psaly různé týmy podle téže specifikace (QF 2.1.2). S76 je náš závěr.

## S77–S80 — dva různé druhy selhání a opravy
*Kotva: „that wait is gone"*
- ✅ 777: verze programu -08 (MH, Safety action). A330: nový algoritmus bez 1,2 s a s vyřazením kolísavé
  jednotky do konce letu (QF 7.1.1).

## S82b–S82c — hledání vzácné chyby
*Kotva: „once in millions of flying hours"*
- ✅ opírá se o S74 (jediný známý případ za víc než 28 mil. hodin A330/A340). Obecná úvaha, ne tvrzení, že se
  oprava zkoušela nebo nezkoušela za letu. „Production“ = slovní hříčka programátorů (ostrý provoz).
