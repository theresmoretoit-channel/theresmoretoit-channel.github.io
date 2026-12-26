# Fact check 219, první kolo (psáno k 0.1, čísla scén podle 0.2)

Výpočty: plochý ΛCDM, H0 = 67,66, Ωm = 0,3111 (Planck 2018 + BAO), numerická integrace.
Vzdálenosti jsou **dnešní** (souhybné), není-li napsáno jinak.

| scéna | tvrzení | ověření | závěr |
|---|---|---|---|
| S03, S29 | Archytás, ruka na okraji, závěr „neomezený“ | Stanford Encyclopedia of Philosophy, heslo Archytas (podle Eudéma) | OK. „asi 2 400 let“: 4. stol. př. n. l. |
| S05 | stáří 13,8 mld. let | Planck 2018 VI, tab. 2: 13,787 ± 0,020 | OK |
| S06, S14 | asi 46 mld. sv. let | Davis a Lineweaver 2004: „about 46 Glyr“; výpočet 46,2 | OK. Je to částicový horizont; mlha sama je 45,3 mld. |
| S11 | nejstarší světlo vyšlo ze 42 mil. sv. let | výpočet 41,5 mil. (45,27 mld. / 1 090,8) | OK |
| S12 | zpočátku se vzdalovalo | Davis a Lineweaver: fotony mimo Hubbleovu sféru se nejdřív vzdalují | OK |
| S13 | vzdálenost vzrostla asi 1 100× | z* = 1089,80, tedy 1 091× | OK, zaokrouhleno |
| S15–S16 | bez středu, vzdálené se vzdaluje všem | standardní homogenní model; řečeno „big distances“, protože Andromeda se blíží | OK |
| S18 | nejvzdálenější galaxie: pár set mil. let po začátku | MoM-z14, z = 14,44, asi 280 mil. let | OK, platí i po dalším rekordu |
| S22 | mlha se vyčistila po 370 000 letech | výpočet 372 tis. | OK |
| S23 | nejstarší světlo jde zachytit anténou jako šum ze všech směrů | APS, Smithsonian (Penzias a Wilson) | OK. Historka z roku 1964 v 0.2 škrtnutá |
| S28 | žádná známka okraje, na velkých měřítkách stejné | homogenita, standardní kosmologie | OK, je to nepřítomnost dokladu a scénář to tak říká |
| S31 | Asteroids 1979, obraz navazuje v obou osách | Wikipedia, Asteroids | OK |
| S37 | plochý na zlomek procenta | Planck 2018 VI, rov. 47b: ΩK = 0,0007 ± 0,0019, „flat to a 1σ accuracy of 0.2 %“ | OK, viz výhrada 1 |
| S34b | povrch Země nemá okraj a není nekonečný; prostor může být kulatý stejně, jen o rozměr víc (námět uživatele 2026-12-23) | uzavřený model FLRW, k = +1: prostor je 3-sféra, konečný objem bez hranice; povrch Země je 2-sféra (2 rozměry, prostor 3) | OK, „maybe“ drží nejistotu: měření dává plochý prostor (S37), velkou kouli nevylučuje (S40). Není to tvrzení, že prostor leží v dalším rozměru |
| S38–S40 | plochý neznamená nekonečný | COMPACT, PRL 2024: 17 netriviálních plochých topologií | OK |
| S42–S43 | shodné kruhy, dva satelity, nic | Cornish a kol. 2004 (WMAP); Planck 2015 XVIII | OK |
| S44 | okruh odsud aspoň téměř 90 mld. sv. let | COMPACT, Part I: > 98,5 % průměru plochy posledního rozptylu, tj. 89,2 mld. | OK |
| S45 | jinudy může vést kratší | tamtéž: smyčka „can avoid us“ a být 2× až 6× kratší než průměr | OK |
| S49 | hranice asi 16 mld. | výpočet 16,6 mld. (horizont událostí) | OK, viz výhrada 2 |
| S51 | asi 95 % viditelného **prostoru** je nedosažitelných | 1 − (16,58 / 46,19)³ = 95,4 %; Freethink uvádí 94 % galaxií | OK, řečeno „space“, ne „galaxies“ |
| S55–S58 | pozorovatel na našem obzoru vidí mlhu, ne nás | symetrie: jejich plocha posledního rozptylu prochází naším místem | OK. Zadání tvrdilo „vidí nás“, opraveno |

## Výhrady

1. **Křivost není uzavřená.** Planck bez BAO táhl k mírně uzavřenému vesmíru; DESI DR2 s reliktním zářením dává
   10³ΩK = 2,1 ± 1,1, tedy asi 2σ na opačnou stranu. „Na zlomek procenta plochý“ platí v obou případech. (DESI jen z výtahu vyhledávání.)
2. **S49–S53 předpokládají, že zrychlování potrvá.** DESI naznačuje, že temná energie může slábnout. Proto „if that carries on as we expect“.

## Nezávislý průchod celého videa (2026-12-22)

Čerstvý agent bez přístupu k tomuto souboru. Žádná scéna není převrácená, výpočty mu vyšly stejně.

| scéna | co bylo špatně | zdroj | oprava |
|---|---|---|---|
| S45 kresba | „1 LAP / 2 LAPS“: od nás existuje šikmá cesta kratší než dvě kola, kresba tedy neukazovala nejkratší cestu | geometrie, přepočteno v `tvar.py` (assert) | šikmá dráha, štítky LONGER / SHORTER; hlas beze změny |
| S37 | 0,2 % nedává trojúhelník ani samotný Planck, až s přehlídkami galaxií (BAO); samotné CMB má ΩK = −0,044 +0,018 −0,015 | Planck 2018 VI, rov. 46b, 47b | hlas „Add in maps of the galaxies…“, nápis „+ GALAXY SURVEYS“ |
| S14 | 46 mld. není startovní čára nejstaršího světla (ta je 45,3), ale částicový horizont | Davis a Lineweaver 2004 | „how far away the edge is now“, nápis taky |
| S34 | smyčka taky nemá konec, „no end“ tedy neříkalo „nekonečný“ | logika, S32 | „doesn't mean infinite“, nápis taky |
| S55 | „there's no wall“ odporovalo S59, i oni svou zeď vidí | S20, S59 | „no wall where they are“ |
| S19 | hned za nejvzdálenějšími známými galaxiemi hvězdy ještě jsou | MoM-z14 | „Further still, it gets dark.“ |

Zamítnuto: S06 na 45 (46 je běžně citovaný poloměr a v kresbě obvod), S11 na 41 (vychází 41,5), S49 na „seventeen“
(16,6, s vyšší H0 15,3), S52 „many of these places“ (věta netvrdí, že jsou nedosažitelné všechny).

Do komentářů: „samotný Planck ukazuje zakřivený vesmír“ (ano, asi −0,04, po přidání přehlídek nula); „jak se světlo mohlo vzdalovat“
(místně letí pořád c, roste vzdálenost); „smyčka 90 mld. se nedá obletět, když je limit 16“ (přesně tak, říká to S49).

## Čísla scén

Po každém škrtu přečíslovat i tuhle tabulku.
