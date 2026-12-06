# 192 — fact check (k `script 0.5.md`, 2026-12-05)

Ověřovaly dva subagenti proti primárním zdrojům, nálezy jsem posoudil
a zapracoval. **[P]** primární, **[S]** sekundární seriózní.
Obsahové farmy se nepoužily.

> **Téma se hýbe ze dne na den.** Před TTS projít znovu S03, S55–S59
> a Wikipedii `RSA_numbers` (rekord 896 bitů).
>
> **Přeověřeno 2026-12-06 před TTS:** prohlášení z 5. 12. beze změny
> (Japan Times, Cointelegraph, Le Temps 6. 12. citují totéž: slabiny
> v matematice, žádná bezprostřední hrozba, NIST PQC nedotčeno, metody
> nezveřejní, migrace do 1. pol. 2027). Novější rekord než RSA-896 se
> nenašel. **Nové:** NYT — NSA žádala obě firmy o pozastavení výzkumu
> kryptografie; ve scénáři není a žádnému tvrzení neodporuje.

## S01–S05 — fáma

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S01 | fáma v listopadu 2026, laboratoř prý prolomila RSA | od 15. 11. (CoinDesk, A. Thorn), Musk 29. 11. odpovídá na příspěvek o prolomení 2048bitového RSA [S: Fortune, CoinDesk] | OK |
| S01 | RSA „one of the oldest locks the internet still uses“ | publikováno 1977; certifikáty viz S13 | OK |
| S02 | Musk: *„I've heard this from a few people.“* | Fortune 1. 12.: jeho *„full contribution“*. Fortune uvádí „Sunday, November 30“, neděle je ale 29. 11. — ve scénáři datum není | OK |
| S02 | Aaronson *„virtually certain“* … *„bombshells for cryptography“* | komentář #23, scottaaronson.blog/?p=10362, 24. 11. 2026 21:48: *„While I'm virtually certain that the labs are, indeed, sitting on one or more bombshells for cryptography…“* [P] | OK |
| S03 | 2. 12. společné prohlášení Bílého domu, NSA a CISA | PDF whitehouse.gov/…/Encryption-Statement.pdf: hlavička *Office of the National Cyber Director / NSA / CISA* [P]. ONCD je součástí Bílého domu | OK |
| S03 | americké AI firmy odhalily objevy, které se týkají části používané kryptografie | *„Recently, American SI companies have disclosed discoveries that impact the security of some cryptography currently in use.“* (SI = *Super Intelligence*). Ve scénáři parafráze, ne citát | OK |
| S04 | neřekli, které | žádný algoritmus ani firma v textu [P] | OK |

## S06 — rekord (S07 o střetu zájmů škrtnuta po draftu 1, rozhodl uživatel)

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S06 | výzkumník s Claude na počítačích Anthropicu, největší veřejně rozložené RSA číslo, září 2026 | Weis, saweis.net/posts/rsa-896.html: *„factored with Claude on September 19, 2026“*, *„about 30 GPU-years of compute time at Anthropic“* [P]. Wikipedia RSA numbers: RSA-896 je největší rozložené. RSA-270 (895 bitů, Lu, 12. 11.?) je o bit menší a jen z Mersenne Forum | OK |

## S08–S14 — co je RSA

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S09 | násobení je snadné i pro velká čísla | obecně známé | OK |
| S11 | 15 = 3 × 5; číslo o 617 číslicích nikdo neumí rychle rozložit | 2048·log₁₀2 = 616,5 → 617 číslic (spočítáno); rychlý klasický algoritmus není znám | OK |
| S12 | kdo zná prvočísla, může podepisovat za tebe a číst, co ti posílají | princip RSA (soukromý klíč z p, q) | OK |
| S13 | klíče té velikosti se pořád používají, např. v mnoha certifikátech webů | CT logy, listopad 2026, 629,3 mil. certifikátů: ECDSA P-256 50,8 %, **RSA-2048 39,4 %**, P-384 6,4 %, RSA-4096 3,1 % (ctlogs.dev) [S]; Scott Helme, top 1M webů, 6/2026: RSA ~47 %, z toho 86 % RSA-2048 [S]. **„many“, ne „most“** — RSA právě ztratilo první místo | OK |
| S14 | nejpřímější cesta: rozložit veřejné číslo na dvě prvočísla | princip RSA; jiné cesty (útoky na podpisy) zazní v S40 | OK |

## S15–S21 — rekordy

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S15 | snaží se o to skoro padesát let; žebříček veřejných výzev | RSA 1977 → 2026 = 49 let; RSA Factoring Challenge (RSA numbers) | OK |
| S16 | únor 2020, šest výzkumníků, 829 bitů, ~2 700 let jednoho jádra | caramba.loria.fr/rsa250.txt: *„February 28, 2020“*, *„roughly 2700 core-years“* (Xeon Gold 6130 2,1 GHz) [P]; Boudot, Gaudry, Guillevic, Heninger, Thomé, Zimmermann, 829 bitů (Zimmermannova stránka rekordů) [P] | OK |
| S17 | šest let nic | mezi RSA-250 (2/2020) a RSA-260 (9/2026) žádný veřejný rekord (Wikipedia; Lu: *„The previous record, RSA-250, was set in February 2020.“*). ~6,5 roku | OK |
| S18 | 3. 9. 2026, Eric Lu, agent Devin, 862 bitů | cognition.com/blog/factoring-rsa-260: *„Factors were produced“* 2026-09-03 01:48:57 UTC; *„my Devins built the world's highest-performance GPU lattice siever“* [P]; 260 číslic = 862 bitů | OK |
| S19 | o 16 dní později Weis s Claude, 896 bitů | 3. 9. → 19. 9. = 16 dní [P] | OK |

## S22–S35 — co AI udělala a proč to nestačí

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S23 | oba rekordy stejnou metodou, GNFS, nejlepší známá od 90. let | Lu: *„a new implementation of the general number field sieve (GNFS) for GPUs“*; Weis: GNFS v CADO-NFS [P]. Pomerance (Notices AMS 1996): NFS nahradilo kvadratické síto na jaře 1996 u RSA-130 [P] | OK |
| S24 | Lu: *essentially* žádný algoritmický pokrok; Weis: práce nezlepšila metodu samotnou | Lu: *„I report essentially no algorithmic advancements“*; Weis: *„This work did not meaninfgully [sic] improve the runtime of the General Number Field Sieve“* — o práci, **ne o Claude** (v0.3 to přisuzovalo Claude, opraveno) | OK |
| S25 | AI přepsala software na grafické čipy | Weis: *„Claude was used to port CADO-NFS to run on GPUs“*; Lu: GPU síto, *„all prior public GNFS factorization records used only CPUs for lattice sieving“* [P] | OK |
| S26 | v mezerách mezi jinou prací, na strojích, které by jinak stály | Weis: *„low-priority job during unused idle time between regular jobs“*; Lu: *„spare or fragmented compute that couldn't be used for other purposes“* [P] | OK |
| S27 | Weis až 2 048 čipů, asi deset dní; Lu ~$400 000 v tržních cenách | Weis: *„a fleet of up to 2048 GPUs“*, *„Total 10.07 days“*; Lu: *„about 4,900 GPU-days… about $400k at current market prices“* [P] | OK |
| S28 | v obou případech výzkumník s AI přizpůsobil software novému hardwaru a překonal šestiletý rekord | viz S18, S25 | OK |
| S30 | práce roste rychleji než číslo | složitost GNFS je subexponenciální v délce čísla | OK |
| S31 | 896 → 1 024 bitů ~30× těžší | **vlastní výpočet** L[1/3, (64/9)^(1/3)] bez o(1): 30,0×. Nezávisle přepočítal i subagent. Řádový odhad | OK |
| S31 | Lu: RSA-1024 dnes ~$30 mil. | *„I estimate the cost of factoring RSA-1024 at market GPU prices to be roughly $30M“* [P] | OK |
| S32 | 1 024 → 2 048 ~miliardkrát těžší | Lu: *„RSA-2048 remains roughly a billion times harder than RSA-1024“* [P]; vlastní výpočet 1,2 × 10⁹ | OK |
| S33 | miliarda × $30 mil. = stovky násobků světové ekonomiky | 3 × 10¹⁶ $; IMF WEO 2025: 118,5 bil. $ → **~250×** | OK |
| S34 | rekordy neohrožují dnešní standardní 2048bitové klíče | Weis: *„It does not impact the security of deployed RSA-2048 keys“*; Lu: *„does not appear to be meaningfully affected“* [P]. **v0.3 mělo „today's RSA keys“ — příliš široké, oba píšou, že 1024 ohrožené je** | opraveno |

## S36–S42 — staré klíče a DeepMind

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S37 | Weis: 1024bitové klíče na dosah mnoha organizací s datacentrovými flotilami GPU | *„it does demonstrates that RSA-1024 keys are vulnerable to many actors with data center-level fleets of GPUs“* [P] | OK |
| S38 | vyřazené před lety, ale některá stará zařízení a systémy je pořád používají a nejdou vždy aktualizovat | CA/B Forum: 1024bitové certifikáty jen do 31. 12. 2013; NIST SP 800-131A: podpis RSA < 2048 *Disallowed* [P]. SandboxAQ (1/2025): ~120 000 klíčů ≤ 1024 bitů na internetu, i weby z top 1M a vládní DNSKEY [S]; ePrint 2026/2131 útočil na skutečné HSM s 1024bitovým klíčem [P]. **„industrial“ vypuštěno** — doklad jen z druhé ruky (2018, SCADA) | OK |
| S39 | listopad 2026, Google DeepMind, AI agenti, nové útoky na 1024bitové klíče | 6. 11., Pushmeet Kohli na X (nečitelné); Interesting Engineering: *„led by Dj Dvijotham and Abhradeep Thakurta… with researchers from UC San Diego and… Inria“* [S] | OK, jen [S] |
| S40 | první útočí na podpisy bez rozkladu čísla; na papíře ~1 600× levnější v jednom nastavení; spuštěné na známém testu ~3,5× méně práce | *„theoretically improves upon the previous best attack“* ~1 600× pro 1024bitové klíče, když útočník ovládá malou část podepisovaných dat; ověřeno *„in a sandbox environment using an already-solved RSA-1024 benchmark… 3.5 times less CPU time“* [S] | OK, jen [S] |
| S41 | druhý rozkládá čísla: při mnoha klíčích každý další ~30× levněji, jen na papíře | *„batch factorization of multiple RSA keys“*, *„the average cost of factoring each additional key by about 30 times“*, neimplementováno [S]. **v0.3 tvrdilo, že ani jeden výsledek nerozkládá číslo — u tohoto špatně, opraveno** | opraveno |
| S42 | ani jeden se netýká 2048bitových klíčů | Kohli (citováno [S]): *„these results only affect obsolete 1024-bit RSA systems“* | OK |

## S43–S52 — lepší metoda a RSA-129

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S45 | nikdo nedokázal, že rozklad je těžký | otevřený problém (není znám důkaz, že faktorizace není v P) | OK |
| S47 | 1977, tři vynálezci RSA zadali výzvu ve Scientific American, číslo o 129 číslicích | Gardner, *Mathematical Games*, SciAm srpen 1977: *„As a challenge to Scientific American readers the M.I.T. group has encoded another message…“* [P, sken] | OK |
| S48 | Rivest odhadl rozklad čísla **zhruba té velikosti** na 40 kvadrilionů let | týž sloupek: *„a 125- or 126-digit number… Rivest estimates that the running time required would be about 40 quadrillion years!“* [P]. **Odhad nebyl přímo pro 129 číslic — proto „about that size“.** Atkins a spol. později psali, že si Rivest nepamatoval, jak k číslu došel (možná o řád víc) — nemění to pointu | opraveno |
| S49–S50 | o 17 let později; 1994; ~600 dobrovolníků; výpočet 8 měsíců; *The magic words are squeamish ossifrage* | Atkins, sci.math 27. 4. 1994: *„about 600 volunteers“*, *„The sieving step… was carried out in 8 months“*, MPQS [P]; Pomerance 1996 | OK |
| S51 | počítače zrychlily, ale hlavně se změnila metoda | Gardner: odhad s *„the best algorithm known“* 1977; kvadratické síto vzniklo ~1981 (Pomerance). Řádově: 1994 ~5 000 MIPS-let proti ~10¹⁶ let → hardware vysvětlí 10⁴–10⁵, zbytek > 10¹⁰ algoritmus (výpočet subagenta, jednou větou to nikdo neříká) | OK |

## S53–S60 — co řekly laboratoře

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S54 | Aaronson později dopsal, že to, čím si je jistý, nedosahuje rychlého rozkladu; *„a rumour is a rumour is a rumour“* | týž komentář, *„[Added later: …] a rumor is a rumor is a rumor, and the parts that I'm "virtually certain" about fall well short of Factoring in P.“* [P]. **v0.3: „the part… breaking factoring“ → „the parts… a fast way to factor large numbers“** (Factoring in P = polynomiální algoritmus) | opraveno |
| S55 | 5. 12. společné prohlášení Anthropicu a OpenAI | anthropic.com/news/joint-statement-cryptography [P] | OK |
| S56 | nezávisle, při testování nevydaných modelů | *„while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet“* [P] | OK |
| S57 | citát | *„The weaknesses are in the underlying mathematics and have always existed.“* [P] | OK |
| S58 | nejsou bezprostřední hrozbou, netýkají se postkvantových standardů; neřekli kterou kryptografii; metody nezveřejní | *„These findings do not affect NIST's post-quantum standards and they aren't an immediate threat to the public.“*; *„are not publishing our methods or exact discovery timelines“* [P]. RSA v textu není. **v0.3 dodávalo „standards meant to replace RSA“ — naznačovalo, že jde o RSA, vypuštěno** | opraveno |
| S59 | přesouvají vlastní systémy na postkvantovou kryptografii z „několika let“ na první polovinu 2027 | *„aggressively bringing forward the migration of our own systems from several years out to the first half of 2027“* [P]. „built to survive future quantum computers“ je obecné vysvětlení pojmu | OK |
| S56 | citát *„in some of the cryptography that protects the internet“*; nahlásili vládě USA; to jsou objevy z prohlášení 2. 12. | *„researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet“*; *„We promptly reported these weaknesses to the US government…“*; stránka odkazuje na oznámení z 2. 12. jako na zmínku o těchto objevech [P] (v0.5) | OK |
| S58 | postkvantové standardy *„rely on different math principles that do not share the same weaknesses“* | doslova na stránce prohlášení [P] (v0.5); potvrzuje i český překlad na Živě 5. 12. | OK |
| S60 | nic z toho neříká, že je RSA prolomené | prohlášení RSA nejmenuje | OK |

## S63–S66 — závěr

Úvaha bez faktických tvrzení navíc; S64 („nobody outside the labs knows“)
plyne ze S58 (metody se nezveřejní).

## Zdroje

- Weis: https://saweis.net/posts/rsa-896.html
- Lu: https://cognition.com/blog/factoring-rsa-260
- RSA-250: https://caramba.loria.fr/rsa250.txt, https://members.loria.fr/PZimmermann/records/factor.html
- Aaronson: https://scottaaronson.blog/?p=10362 (komentář #23)
- Fortune (Musk): https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/
- ONCD/NSA/CISA: https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf
- Anthropic + OpenAI: https://www.anthropic.com/news/joint-statement-cryptography
- DeepMind: https://interestingengineering.com/ai-robotics/1600x-faster-google-deepmind-agents-expose-weaknesses-in-older-encryption-methods
- Forgery HSM: https://eprint.iacr.org/2026/2131
- RSA-129: Gardner 1977 (http://simson.net/ref/1977/Gardner_RSA.pdf), Atkins 1994 (https://groups.google.com/g/sci.math/c/9-A8sngH7ag), Pomerance 1996 (https://math.dartmouth.edu/~carlp/PDF/paper109.pdf)
- Certifikáty: https://ctlogs.dev/blog/post-quantum-tls-certificates, https://scotthelme.co.uk/top-1-million-analysis-june-2026-the-state-of-crypto/
- 1024 v provozu: https://cryptographycaffe.sandboxaq.com/posts/survey-public-keys-internet/, NIST SP 800-131A Rev. 2
- HDP: IMF WEO DataMapper NGDPD 2025

## Přidáno po draftu 1 (2026-12-06)

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S11b | prvočíslo nejde rozložit na součin menších čísel; součin dvou prvočísel se rozloží jediným způsobem; nemá malého dělitele | definice prvočísla; jednoznačnost rozkladu (základní věta aritmetiky): netriviální dělitelé čísla pq jsou jen p a q. Ilustrace v obraze spočítaná (`assert`): 15 = 3 × 5 jediný rozklad, 24 = 2 × 12 = 3 × 8 = 4 × 6 | OK |
| S38b | 1024bitový klíč, třeba SSH, je čas vyměnit | NIST SP 800-131A Rev. 2 (2019), Table 2: generování podpisu RSA `len(n) < 2048` **Disallowed** [P] (SSH přihlášení klíčem = podpis). OpenSSH 8.0: *„Increase the default RSA key size to 3072 bits“* [P]. GitHub changelog 2026-09-22: *„All new RSA SSH keys uploaded after October 14, 2026 must be at least 3072 bits in size“* [P] | OK |
| S38b obraz | `ssh-keygen -l -f` vypíše velikost klíče v bitech, `ssh-keygen -t ed25519` vytvoří nový | manuál ssh-keygen; otisk v obraze vynechán (…) | OK |
| S11c | prvočísel té velikosti (1024 bitů) je zhruba 10^305, víc než atomů ve vesmíru | věta o prvočíslech: počet v [2^1023, 2^1024) ≈ 2^1023 / ln(2^1023,5) = 1,27 × 10^305 (spočítáno, `assert` v rsa.py). Atomů v pozorovatelném vesmíru ~10^78–10^82 (běžně citovaný odhad) [S] | OK |
| S59b | 1994 Peter Shor: rychlý rozklad velkých čísel, ale jen na velkém kvantovém počítači; dost velký zatím nikdo nepostavil | P. W. Shor, *Algorithms for quantum computation: discrete logarithms and factoring*, FOCS 1994 (listopad 1994) [P]; polynomiální čas na kvantovém počítači. Rozklad RSA-2048 kvantovým počítačem nikdo neohlásil; prohlášení z 5. 12. mluví o *future* quantum computers [P] | OK |
| S59c | postkvantová kryptografie = nové zámky na jiné matematice, žádná známá metoda je rychle neprolomí na klasickém ani kvantovém počítači | NIST FIPS 203/204/205 (13. 8. 2024): ML-KEM a ML-DSA na mřížkách, SLH-DSA na hašovacích funkcích, navržené proti klasickým i kvantovým útokům [P]. Prohlášení 5. 12.: *„rely on different math principles that do not share the same weaknesses“* [P] | OK |
