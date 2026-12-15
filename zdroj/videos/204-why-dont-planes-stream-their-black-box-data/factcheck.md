# 204 — fact check (scénář 0.1, 2026-12-14)

Stav: ✅ doloženo · ⚠️ doloženo s výhradou / potřebuje primární zdroj · ❌ neprošlo

## S01–S04 — ACARS zprávy AF447
- **24 zpráv v posledních minutách, posílá je letadlo samo přes satelit** — ✅
  BEA (stránka vyšetřování): mezi 2:10 a 2:15 poziční zpráva + 24 údržbových
  zpráv ACARS. https://bea.aero/en/investigation-reports/notified-events/detail/accident-to-the-airbus-a330-203-registered-f-gzcp-and-operated-by-air-france-occured-on-06-01-2009-in-the-atlantic-ocean/ ;
  FlightGlobal „Investigators: missing A330's ACARS sent 24 error messages“.
  „Last four minutes“: 2:10–2:14 podle FlightGlobal (5 poruch + 19 varování). ⚠️ ověřit
  v předběžné zprávě BEA F-CP090601 (červenec 2009), jestli 4 nebo 5 minut.
- **Nesouhlasné rychlosti, odpojený autopilot** — ✅ obsah zpráv (nekonzistence
  měřených rychlostí, autopilot/autothrust); BEA předběžná zpráva.
- **Zprávy pak přestaly** — ✅ BEA odvozuje čas nehody z přerušení zpráv ACARS.
- Mechanismus přetažení se NEvypráví (je v 153, S53–S55).

## S05–S07 — hledání AF447
- **Do několika dní věděli zhruba kde a co se začalo kazit** — ✅ poslední
  poziční zpráva ACARS; vrak 6,5 NM SSV od poslední vyslané polohy (ISASI 2011).
- **Dvě oranžové skříňky** — ✅ FDR a CVR.
- **Čtyři hledání, skoro dva roky, skoro 4 km** — ✅ ISASI 2011 (BEA/Phoenix/WHOI):
  čtyři podmořské kampaně + vyzvednutí, vrak 3. 4. 2011 ve 4. kampani v hloubce
  3 900 m; FDR vyzvednut ~1. 5., CVR 2.–3. 5. 2011 (pád 1. 6. 2009 → 23 měsíců).
  Náklady podmořského hledání 34,6 mil. € (ve scénáři nejsou).
  https://isasi.org/Documents/ISASI-2011-Paper-BEA-PHOENIX-WHOI-A4.pdf

## S08–S09 — MH370
- **Pět let po AF447 (2009 → 2014), zmizel nad Indickým oceánem** — ✅ 8. 3. 2014.
- **Záznamníky nikdy nenalezeny** — ✅ k 14. 12. 2026.
- **„Tento měsíc je tam zase loď“** — ✅ hledání Ocean Infinity obnoveno 6. 12. 2026
  (loď Armada 86-05, smlouva „no find, no fee“ do 30. 6. 2027).
  https://www.aljazeera.com/news/2026/12/7/search-for-missing-malaysia-airlines-flight-mh370-resumes
  ⚠️ **Časově citlivé:** platí, dokud video vyjde v prosinci 2026 / do konce kampaně.
  Před nahráním ověřit, že hledání pořád běží.

## S10, S17 — cestující streamuje video
- Wi-fi na palubě s video streamingem běžná (Starlink, Viasat, Ku/Ka) — ✅ obecně známé;
  „row thirty“ je ilustrační.

## S12–S16 — objem dat
- **Moderní FDR ~2 000 hodnot** — ✅ Flight Safety Foundation 2008: FDR funkce
  EAFR (GE) na 787 zaznamenává ~2 000 parametrů. Minimum FAA je 88.
- **„Mnohé několikrát za sekundu“** — ✅ vzorkování parametrů FDR 0,25–8 Hz
  (podle ED-112/Annex 6; řídicí plochy a přetížení vyšší frekvencí). ⚠️ dohledat
  konkrétní tabulku Annex 6, App. 8.
- **Klasický formát ≈ jeden telefonní hovor** — ✅ spočítáno: ARINC 717 má
  64–1 024 slov/s po 12 bitech → max. 12,3 kbit/s; hovor GSM FR 13 kbit/s,
  AMR 4,75–12,2 kbit/s. Podpora: ITU-T FG-AC (2016): souvislé streamování má
  „relatively low bandwidth requirement per aircraft but the largest global
  requirement“. https://www.itu.int/dms_pub/itu-t/opb/fg/T-FG-AC-2016-5-PDF-E.pdf
  Výhrada: novější rekordéry (ARINC 767/Ethernet) mají víc, proto „classic format“.

## S18–S22 — škála a cena
- **Víc než 10 000 letadel ve vzduchu naráz** — ⚠️ Flightradar24 hlásí ve špičce
  přes 20 000 sledovaných letadel včetně všeobecného letectví; komerčních
  linek je ve špičce řádově 10–15 tis. Dohledat primární číslo FR24, jinak
  formulovat „thousands“.
- **Skoro nic z toho by se nečetlo / havárie vzácné** — ✅ úsudek; řádově
  jedna smrtelná nehoda na miliony letů (IATA).
- **Námitka aerolinek je trvalá cena „pro jistotu“** — ✅ industry odhady:
  satelitní přenos ~3–7 USD/min (Iridium), plné streamování „stovky milionů
  dolarů ročně“ pro velkou aerolinku (Aerospace America/AIAA, CBC 2014).
  Čísla jsou z 2014–2016, proto ve scénáři nejsou.

## S23–S26(škrt S27) — satelitní spojení
- **Nad oceánem jen satelit; spoje byly pomalé, drahé a místy chyběly** — ✅
  Inmarsat (geostacionární) nepokrývá polární oblasti; Iridium pokrývá, ale ITU:
  úzkopásmový spoj nestačí na streamování běžných formátů FDR.
- **Anténa nahoře, mířená k obloze; letadlo v nestandardní poloze ji může ztratit** —
  ⚠️ úsudek z geometrie (satcom antény na hřbetě trupu). Najít zdroj (BEA Flight
  Data Recovery WG 2009 zmiňuje ztrátu spojení při neobvyklé poloze?).

## S24b — Starlink (přidáno v 0.5, nápad uživatele 2026-12-14)
- **„networks like Starlink are closing those gaps“** — ✅ Starlink Aviation: satelity na nízké
  oběžné dráze s optickými mezisatelitními spoji, které podle SpaceX dávají souvislou službu i daleko
  od pozemních stanic, nad otevřeným oceánem a v polárních oblastech. https://starlink.com/aviation
  „Closing“, ne „closed“: služba je pro palubní Wi-Fi cestujících, pro bezpečnostní komunikaci
  certifikovaná nebyla (Aviation Week, ~2024; aktuální stav neověřen, ve scénáři se netvrdí).
  https://aviationweek.com/business-aviation/interiors-connectivity/early-reviews-are-rave-new-satcom-system
- **„Some airlines already offer fast Wi-Fi far out over the ocean“** — ✅ United (Starlink na hlavní
  i regionální flotile, případová studie SpaceX), Alaska Airlines od 2026; Starlink sám uvádí lety
  nad otevřeným oceánem. https://content.spacex.com/cms-assets/Case%20study%20%28done%29/connectivity%20business%201_United.pdf ;
  https://news.alaskaair.com/guest-experience/alaska-airlines-to-launch-new-era-of-inflight-connectivity/
- Nesouvisí s argumentem napájení (S26–S30): terminál bez elektřiny nevysílá stejně jako ostatní.

## S27–S29 — Jeju Air 2216
- **Prosinec 2024, Jižní Korea, oba záznamníky přestaly ~4 min před nárazem** — ✅
  ministerstvo dopravy 11. 1. 2025 (Al Jazeera, NBC, AvWeb). Nehoda 29. 12. 2024.
- **Podezření na ztrátu elektrického napájení, ADS-B přestal ve stejnou chvíli** — ⚠️
  pracovní teorie z ledna 2025 (AvWeb: ADS-B přestal vysílat současně). Ověřit
  aktuální stav vyšetřování ARAIB (předběžná/konečná zpráva).

## S30–S33 — odolnost
- **3 400 g, 1 100 °C po dobu 1 h, tlak hlubokého oceánu** — ✅ ED-112A / TSO-C124:
  náraz 3 400 g (6,5 ms), oheň 1 100 °C 60 min, tlak odpovídající 20 000 ft
  (6 km) mořské vody 30 dní. TSB Canada backgrounder 2020.
  https://bst-tsb.gc.ca/eng/medias-media/fiches-facts/a20f0002/enregistreurs-recorders/20200309.html

## S34–S39 — CVR a soukromí
- **CVR zaznamenává hovor, zvuky, alarmy, motory** — ✅ (mikrofon v kokpitu + kanály posádky).
- **Odbory pilotů desítky let bojují o omezení použití nahrávek** — ✅ ALPA (od 60. let),
  IFALPA proti video záznamu („massive infringement of privacy“).
- **1988, USA, nahrávka v televizních zprávách** — ✅ Delta 1141 (31. 8. 1988),
  ALPA uvádí, že pásky pustily večerní zprávy. ⚠️ ALPA zdroj je advokační; dohledat
  nezávislé potvrzení.
- **Mezinárodní pravidla nahrávky chrání** — ✅ ICAO Annex 13, 5.12 (ochrana záznamů).
- **Piloti argumentují, že stream je další místo úniku** — ⚠️ obecný argument IFALPA
  o zneužití nahrávek; přesná formulace „stream“ dohledána nebyla — ve scénáři
  je „argue“, ne citace. Zvážit „worry“.

## S42–S45 — BEA, triggered transmission
- **Po AF447 pracovní skupina BEA, nápad: vysílat až při detekci nouze** — ✅
  Flight Data Recovery WG (2009) → Triggered Transmission of Flight Data WG
  (březen 2010, zpráva 18. 3. 2011).
- **Kritéria z omezené sady parametrů zachytila 100 % studovaných nehod/incidentů
  při nízkém počtu planých poplachů** — ✅ zpráva BEA 2011.
  https://bea.aero/fileadmin/uploads/tx_elyextendttnews/triggered.transmission.of.flight.data_03.pdf

## S46–S48 — GADSS
- **Autonomous distress tracking, velká letadla s osvědčením od 2025, poloha aspoň
  1× za minutu** — ✅ ICAO Annex 6: letouny nad 27 000 kg MTOM s prvním osvědčením
  letové způsobilosti od 1. 1. 2025 (posunuto z 2021 a 2023); 1×/min v nouzi.
  ✅ OVĚŘENO 2026-12-14: CofA poprvé vydané **od 1. 1. 2024**, požadavek **platí od 1. 1. 2025**
  (ICAO A42 WP/331: „over 27 000 kg … certificate of airworthiness first issued on or after
  1 January 2024 … autonomously transmit … at least once every minute when in distress“).
  https://www.icao.int/sites/default/files/Meetings/a42/Documents/WP/wp_331_en.pdf ;
  https://www.icao.int/sites/default/files/MID/MeetingDocs/2024/MID%20SAR%20Workshop/PPT/PPT9-Autonomous-Distress-Tracking-and-SIT-185-messages.pdf
  Výhrady (scénář je netvrdí): jde o standard ICAO, závazný převzetím státy; ELT(DT) dostal první
  typové schválení 2022 a zavádění vázne (ICAO A42 WP/284). „Have had to“ = požadavek, ne plnění.
- **Běžné sledování aspoň každých 15 min nad odlehlými oblastmi** — ✅ GADSS
  normal tracking od 8. 11. 2018 (letouny nad 45 500 kg a 19 sedadel, kde chybí
  ATS surveillance). ⚠️ ve scénáři „ordinary airliner“ — sedí pro velká letadla.

## S52–S57 — změny skříněk
- **Podvodní maják 90 dní, 3× déle (dřív 30)** — ✅ EASA: od 1. 1. 2018 (FDR) /
  1. 1. 2020 (CVR) minimálně 90 dní; dřív 30.
- **CVR dřív 2 h, nová letadla 25 h** — ✅ ICAO pro letouny nad 27 t s CofA od
  1. 1. 2021; EASA tamtéž; FAA konečné pravidlo 2. 2. 2026 pro letadla 30+ míst
  vyrobená od 16. 5. 2025. https://www.federalregister.gov/documents/2026/02/02/2026-02110/25-hour-cockpit-voice-recorder-cvr-requirement-new-aircraft-production
- **Některé nové Airbusy: jeden záznamník vzadu, odhodí se a plave** — ✅ Airbus
  2017 (A350, A321XLR, A330neo; ADFR od L3/Leonardo DRS, plave, ELT). ⚠️ umístění
  „near the tail“ ověřit (zadní část trupu); potvrdit, že je v provozu (EIS 2021?).

## S58–S61 — MH370
- **ACARS přestal < 30 min po startu** — ✅ start 00:42, poslední ACARS 01:07 MYT.
- **Transpondér krátce poté** — ✅ 01:21.
- **Skoro 7 h jen satelitní „handshakes“, ~1× za hodinu, nic víc než „jsem tu“** — ✅
  Inmarsat, sedm spojení, poslední 08:19 (01:21 → 08:19 ≈ 7 h). Hodinové
  dotazy stanice; zprávy neobsahovaly polohu.
- **Z nich oblouk přes jižní Indický oceán; tam se pořád hledá** — ✅ 7. oblouk;
  ATSB, hledání 120 000 km² pozastaveno 17. 1. 2017; současné hledání u 7. oblouku.

## Změny ve verzi 0.2 (podle `zpetna vazba 0.1.txt`)
- S01 „last four minutes“ — ✅ uzavřeno: BEA uvádí 02:10–02:14.
- S09 — „this month“ nahrazeno „In December 2026“ (6. 12. 2026, Armada 86-05) — už nezastará.
- S16 — „roughly the bandwidth of a basic phone call“ (výpočet ARINC 717 platí).
- S18 — přesné číslo 10 000 nahrazeno „thousands“, protože primární zdroj se nenašel.
- Původní S27 (anténa ztratí spojení při neobvyklé poloze) — **škrtnuto**, šlo o úsudek bez zdroje.
- S29 — „around the same time“ (ADS-B podle AvWeb); příčina zůstává formulovaná jako podezření.
- S31 — „It's tested against…“: jde o certifikační zkoušky ED-112A, ne o záruku.
- S47 — „Since January 2025, newly built heavy airliners“. Podle zpětné vazby je to CofA od
  1. 1. 2024 a povinnost od 1. 1. 2025, podle slidu ICAO CofA od 1. 1. 2025. Formulace platí
  v obou případech. ⚠️ ověřit text Annex 6, 6.18.
- S48 — „tracked every fifteen minutes or less“ místo „each airliner reports“. Normal
  tracking GADSS platí od 8. 11. 2018, je to tedy změna po MH370.
- S49–S51 — nový blok poloha vs. záznam: definice FDR/CVR, žádné nové číslo.
- S53 — „instead of thirty“ (EASA od 2018/2020).
- S54 — „On new heavy airliners“: 25 h CVR platí pro >27 t (ICAO CofA od 2021; ve zpětné vazbě
  EASA 2022). Bez data. ⚠️ ověřit datum EU.
- S55–S56 — ADFR: Airbus 2017, oddělí se při strukturální deformaci nebo ponoření, plave a
  vysílá polohu (ELT); určen pro dálkové typy (A321LR/XLR, A330neo, A350). „Some of its
  long-range jets“, tedy ne každý kus. ⚠️ ověřit, že je v provozu.

## Změny ve verzi 0.3 (podle `zpetna vazba 0.2.txt`)
- S05 — „some of the systems that had failed“ místo „what had started to go wrong“.
- S14 — „the position of the control surfaces“ (FDR nemá úplně všechno).
- S22 — „the real economic problem“: aerolinkám se nepřisuzuje postoj bez zdroje.
- S27 — „that's a problem when the aircraft loses electrical power“.
- S30 — „the moments when investigators need the data most can also be the moments
  when transmission fails“: platí obecně, netvrdí, že to nastane u každé nehody.
- S45 — **čísla z primárního zdroje** ✅ BEA, *Triggered Transmission of Flight Data*,
  18. 3. 2011: soubor „44 accidents and 24 incidents“ = 68, „of the 68 accidents and
  incidents, all were detected“; normální lety 621 (212 A320, 217 A330, 192 B777),
  „nuisance trigger rate is therefore 2 out of 621 flights“. (Výsledek binární logiky;
  podle téže zprávy fuzzy logika odstranila i tyto dva poplachy. Ve scénáři je konzervativnější číslo.)
  https://bea.aero/fileadmin/uploads/tx_elyextendttnews/triggered.transmission.of.flight.data_03.pdf
- S47, S54 — „newly certified“: požadavky ICAO se vážou na první vydání osvědčení
  letové způsobilosti, ne na datum výroby.
- S50 — „what the crew heard“: CVR zaznamenává zvuk, ne to, co posádka viděla.
- S55–S56 — ADFR popsán jako vyvinutá technologie („developed“, „designed to“), ne jako
  běžná výbava. Spouští se „in case of significant structural deformation or water
  submersion“ (Airbus 2017); vystřelí se pružinou z oblasti ocasu; FDR+CVR+ELT v jednom.
  Do provozu: cíl 2021 (FlightGlobal 2019). Skutečné zavedení nepotvrzeno, ve scénáři se netvrdí.
- S38 — 1988: ✅ Delta 1141 (31. 8. 1988, DFW); nahrávky podle Wikipedie opakovaně vysílaly
  sdělovací prostředky a ALPA to uvádí jako spouštěč zákonné ochrany CVR. Ve scénáři bez čísla letu.
- S29 — Jeju: ✅ podle předběžných zjištění ARAIB (červenec 2025) přestaly záznamníky
  zaznamenávat 5 s po vypnutí levého motoru. Letadlo nemělo nezávislý zdroj pro
  záznamníky (RIPS). „Suspect … lost electrical power“ tedy sedí; konečná zpráva zatím nedohledána.
- S65 — otázka do komentářů změněna v 0.5 (uživatel 2026-12-14, varianta C: „Would you feel any safer knowing your flight was being streamed to the ground the whole way?“). Netvrdí nic ověřitelného.

## Změny ve verzi 0.4 (podle `zpetna vazba 0.3.txt`)
- S09 „another search began“; S22 „the economic problem“.
- S45 přesně „six hundred and twenty-one“ normálních letů (BEA 2011, 2 z 621).
- S60 „satellite system exchanging brief handshakes“ ✅ Inmarsat: automatické handshaky (log-on/log-on acknowledge) mezi pozemní stanicí přes satelit a terminálem letadla, bez dat o poloze.

## Změny ve verzi 0.6 (podle poslechu a `zpetna vazba draft.txt`, 2026-12-14)
- S60–S61: „learning nothing more than ‚still here‘“ → „They carried no position, only their timing.“
  a „From that timing alone, investigators drew an arc“ — ✅ 7. oblouk je odvozený z časování
  handshaků (BTO, vzdálenost od satelitu); stará věta zamlčovala, že signály nesly použitelnou informaci.
  (Frekvence BFO posloužila k volbě jižní větve; „alone“ se vztahuje k oblouku, ne k místu na něm.)
- S64: „the moment it detects serious trouble“ — ✅ odpovídá ADT (letadlo samo rozpozná nouzi, S43, S47).
- S23: jen uvozovky kolem „just send it“, význam beze změny.

## Otevřené ⚠️ před TTS
1. ~~S47 — datum ADT~~ uzavřeno 2026-12-14: CofA od 1. 1. 2024, účinnost 1. 1. 2025 (viz S46–S48).
2. S54 — datum 25 h CVR v EU; ve scénáři datum není, nic neblokuje.
3. S29 — konečná zpráva ARAIB, jestli vyšla.

## Nález PO ZVEŘEJNĚNÍ (2026-12-15, při fact checku shortu 204/01)
- ❌ **S60 „For almost seven hours after that, the only trace was a satellite system…“ je nepřesné.**
  „After that“ = po ztrátě transpondéru (01:21). Vojenský primární radar letadlo zachytil ještě do **02:22**
  místního času (18:22 UTC; ATSB, shodně Wikipedie), první handshake přišel 02:25. Jedinou stopou byly
  handshaky asi **šest** hodin (02:22 → 08:19). Oblouk ani závěr videa to nemění. **Rozhodl uživatel
  2026-12-15: video se kvůli tomu nemaže ani nenahrává znovu.**
