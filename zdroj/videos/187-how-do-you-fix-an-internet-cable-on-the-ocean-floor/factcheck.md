# 187 — fact check (scénář v0.3 → v0.4)

Prověřeno 2026-12-03 proti plným textům zdrojů (staženo `curl`, PDF přes
`pdftotext`). Závěr: ✅ platí · ✏️ opraveno ve scénáři (v0.4) ·
⚠️ platí s výhradou (formulace je zvolená tak, aby výhradu unesla).
Typ zdroje: P primární, S sekundární.

Zdroje, na které se níž odkazuje:
- **Verge** — J. Dzieza, *The cargo ships that repair the internet*, The Verge 16. 4. 2024 (S, reportáž z lodi *Ocean Link*)
- **Drew** — S. Drew (TE SubCom), *Problems Faced by Industry in Subsea Cable Repair*, CIL/ICPC 2011 (P)
- **KIS-ORCA** — *Maintenance and repair operations*, kis-orca.org (S, průmyslový portál)
- **FCC** — CSRIC IV WG8, *Final Report 1: Spatial Separation*, 12/2014 (P)
- **hackaday** — *Undersea cable repair*, 30. 7. 2024 (S)
- **Clare** — Clare, Yeo et al. 2023, *Science* (AAM, NORA) (P)
- **Anritsu** — aplikační list MW90010A C-OTDR (P, výrobce)
- **ICPC** — iscpc.org, Media enquiries (P); **ITU** — backgrounder *Submarine cable resilience* (P)
- **TeleGeography** — Submarine cable FAQ (P); **heise** — rozhovor s J. Frankenem, 11. 2. 2025 (S)
- **ISA** — International Seabed Authority, Technical Study 14 (P)
- **Wiki** — *Transatlantic telegraph cable* (S, cituje Bright 1898)

## S01 — „under the Atlantic, five kilometres down“ ✅
Modelová situace. Hlubokomořské pláně Atlantiku leží ve 4–6 km.

## S02 — puls světla, ozvěna, „before long… remarkably precisely“ ✅ ⚠️
C-OTDR měří zpětný Rayleighův rozptyl, *„accurate fault location to within
10 meters“* (Anritsu). ⚠️ Drew: *„Some fault locations are quickly & precisely
determined“*, jindy *„may take hours or days to confirm“*. „Before long“
to unese, přesné číslo ve scénáři záměrně není.

## S03–S04 — hák naslepo; nejdřív kabel přeříznou ✅
KIS-ORCA: *„The ship grapples for the cable using a large cutting grapnel
(a hook), towing it along the seabed until it catches the cable. The cable
is then raised off the seabed and cut.“* Drew, slide 12: *„One common method
starts with the ship dragging a cutting grapnel to cut the cable.“*

## S05 — „about two hundred times a year… nearly four a week“ ✅
ICPC: *„approximately 150–200 … faults occur globally each year“*. ITU: 170
oprav v roce 2025, *„almost four cable failures per week“*. Průměr 2010–2024
199/rok (Palmer-Felgate přes submarinenetworks.com, S). 200/52 = 3,85.

## S06 — většinou mělčina, většinou lidé: sítě a kotvy ✅
ICPC: *„Around 70–80% are caused by accidental human activity, such as
commercial fishing activity and ships’ anchors“*; *„Cable damage is most
common in waters shallower than 300m“*.

## S07 — u pobřeží ocelový pancíř a zakopání; v hlubině zahradní hadice ✅
FCC: *„In shallow coastal areas, submarine cables are typically armored
externally with steel wire rod and buried to a depth of up to two meters.“*
TeleGeography: *„For most of its journey across the ocean, a cable is
typically as wide as a garden hose.“*

## S08 — v hlubině poruch méně, spíš příroda; nejtěžší oprava ⚠️
Podle rešerše ICPC/UNEP 2009 (kap. 6): ≥ 31 % poruch v hluboké vodě je
přírodních; KIS-ORCA: pod 1 000 m téměř vždy příroda (S). „More often
nature“ je srovnání s mělčinou, ne tvrzení „většinou“. Zprávu ICPC/UNEP
se tentokrát nepodařilo stáhnout (UN Digital Library vrací 403), čísla
jsou tedy převzatá z rešerše. „Hardest to fix“: Verge (*„beyond 8,000 feet
… simple is best“*, Ocean Link 19 h tahání, měsíc na první opravu).

## S10–S11 — ozvěna dává vzdálenost VE KABELU, ne místo na mapě ✅
Anritsu (Rayleighův rozptyl, čas → vzdálenost). Drew, slide 7: *„Shore
instruments measure length of cable to fault, but if cable has been dragged
off its route, position is changed.“*

## S12 — „whatever broke the cable usually moved it too“ ✏️
Drew to uvádí jako možnost („if“), ne jako pravidlo. v0.4: **„often moved
it too“**.

## S13 — Tonga 2022, kabel 5 km od položené trasy ✅
Clare: *„the international cable was recovered at a distance of 5 km to the
north of its originally laid position, towards the volcano.“*

## S14 — 5 km je tma; kabel asi 2 cm ✅
Pod ~1 000 m nepronikne sluneční světlo. Hlubinný kabel 17–21 mm (rešerše,
ICPC/UNEP 2009), TeleGeography „garden hose“.

## S15 — v mělčině tón po kabelu a robot; robot japonské lodi ~2,5 km ✅
heise: *„If current is passed through the cable, it generates an
electromagnetic field that can be measured by the sensors on a repair
ship.“* Verge: ROV *MARCAS* na *Ocean Link* *„capable of operating at up to
8,000ft“* (2 438 m). FCC: *„ROV use is limited to … depths between 50 and
2000 meters“*.

## S16–S18 — kotvička na laně, napříč trasou, sleduje se tah ✅
Verge: *„beyond 8,000 feet or so … simple is best“*; *„A steady rise; the
cable had been caught.“* FCC: *„dragged in a direction perpendicular to the
cable“*. hackaday: *„travels perpendicular to the path of the cable“*.

## S19 — „more than six hours“ jen na dno ✅
Verge: *„The ocean floor was more than three miles down, and it took the
grapnel more than six hours to hit bottom.“*

## S20–S24 — proč nejde zvednout vcelku ✏️
- Verge: *„cables are laid with so little slack that they cannot be pulled
  to the surface in one piece“*. ISA: lodě kladou kabel tak, aby *„avoid
  cable slack when laid by following the seabed contour“*.
- **S22 „two or three percent longer“** (ICPC/UNEP 2009, s. 24, podle
  rešerše) se nepodařilo ověřit v plném textu (403). v0.4: **„The cable was
  laid / with very little slack.“** — obě věty jsou doložené.
- **S23** geometrie (V): zvednout bod z hloubky D při rezervě s znamená
  odlepit kabel na vzdálenost x ≥ D/√(2s+s²) na každou stranu; pro 5 km
  a 2–3 % je to **20–25 km**. „Kilometres in each direction“ platí.
- **S24 „would break long before it reached the ship“** bylo zesílení, které
  zdroj neříká. v0.4: **„Pull anyway, / and it won't come up in one piece.“**
  (parafráze Verge). Fyziku dokládá i S29: posádka zpomalila *„lest the
  cable snap“*.

## S25–S27 — řez na dně čepelí, dva volné konce ✅
hackaday: *„the cable is forced against a cutting blade in the crotch of the
grapnel, eventually severing it cleanly and completely. The cut ends fall
back to the bottom“*.

## S28 — druhá kotvička, která drží ✅
Drew, slide 13: *„After the cutting drive, the holding drive picks up one
end of the cable“*.

## S29 — *Ocean Link* 2011, 3 m/min, 19 h ✏️
Verge: *„The tension was rising too high too fast… He ordered the winding
engine to slow lest the cable snap, reeling in the grapnel at a grinding
10 feet per minute… after 19 hours of winding, the cable reached the
surface.“* 3 m/min **nebylo stálé tempo** (19 h × 3 m/min = 3,5 km, hloubka
přes 4,8 km), bylo to zpomalení kvůli tahu. v0.4: *„the tension climbed so
fast / that the crew slowed the winch / to about three metres a minute, / so
the cable wouldn't snap. / It took nineteen hours.“*

## S30 — „so tangled … cut it again on the seabed and start over“ ✏️
Verge: kabel byl **zmrzačený** (*„mangled“*, obal stržený tahem, smyčky
„jako Slinky“), ne zamotaný; nebezpečný na palubě. Posádka nasadila řezací
kotvičku a kabel spustila zpět **pod hladinu**, kde se přeřízl a klesl na
dno, takže se neřezal na dně. *„It took the Ocean Link a month to complete
its first repair.“* v0.4: *„it was so badly mangled / that it wasn't safe
to keep on board. / The crew cut it loose / and let it sink back down. /
That first repair took a month.“*

## S31–S34 — test ke břehu, odříznout, bóje, druhý konec, vložený kus ✅
Drew, slides 13–15: *„The end is tested to see if there are any more faults
between it and shore… Any damaged cable is cut out… the first end is left on
a buoy… the ship adds a piece of spare cable long enough to reach between
the ends“*.

## S35–S37 — svařování vlákno po vláknu ✅
Verge: sonická lázeň, *„cleaves their ends at perfect right angles“*,
*„fusion splicer … aligns the ends and zaps an electric arc between them,
melting the glass together“*. Jádro jednovidového vlákna ~9 µm, vlas
~50–100 µm → „about a tenth“ sedí.

## S36 — „in a clean room on the ship“ ✏️
Verge výslovně: *„not in a seismically isolated clean room but in the belly
of a rocking ship“*. heise: *„a special room on board … sealed so that no
dust can get in“*. v0.4: **„In a sealed, dust-free room on the ship“**.

## S38 — „pulled to test it, sleeved, packed into a joint box“ ✏️ ⚠️
Tahová zkouška spoje a ochranná trubička ve zdrojích nejsou (v rešerši
připsány Verge omylem). Verge: *„winds the newly spliced fiber into a metal
tube called a joint box“*. v0.4: *„Each weld is checked, / then wound into
a metal joint box.“* ⚠️ Obnovení vrstev (měď, ocel, izolace) je obecně
správně (Verge vyjmenovává vrstvy, které se odstraní), konkrétní postup
spojky (UJ) jsme nečetli.

## S39 — spoj 12–24 h, loď stojí, kabel visí ✅
Drew, slide 18: *„One splice may take 12-24 hours with ship stationary &
cable suspended in water column“*.

## S40–S41 — první spoj, plavba k bóji, finální spoj se dvěma kabely ✅
Verge: *„On the first splice, the ship can pivot 360 degrees around the
dangling cable … on the second splice, there are two cables hanging off the
prow“*.

## S42–S44 — oprava v 5 km přidá přes 12 km ✅ ⚠️
FCC: *„This additional section is typically two-and-a-half times the depth
of water in length.“* 2,5 × 5 km = 12,5 km. Verge: *„every repair makes
a cable longer — in deep water, by several miles“*; konkrétní smyčka
*Ocean Link* *„12-mile loop“*. ⚠️ „a break that might be a few metres long“:
samotné místo zlomu může být krátké, odřízne se ale i několik set metrů
(heise) — formulace „might be“ to unese.

## S45 — smyčka stranou, kolmo na trasu ✅
KIS-ORCA: *„Final Splice Bights are laid on the seabed at right angles to
cable line. The crown of the bight may be up to 2 x water depth from
chartered cable line.“* Verge: *„the loop of new cable is towed to the side
of the original route“*.

## S47–S48 — test, provoz; dny, někdy týdny ✅
Drew: typicky několik dní plavby + 3–5 dní na místě; KIS-ORCA *„many days“*;
Tonga 5 týdnů, *Ocean Link* měsíc.

## S49 — Tonga: skoro odříznutá 5 týdnů, loď 2 500 km ✅
Clare: *„The international cable repair took five weeks, as the closest
repair ship was 2500 km away in Papua New Guinea“*; *„Communications were
limited across the Kingdom“*. NPR/AP: obnoveno 22. 2. 2022, *„more than five
weeks after“*.

## S51 — 1865, *Great Eastern*, kabel praskl, konec klesl ~4 km ✅
Wiki: *„More than halfway across, the cable broke“*; *„Locating a cable
2.5 mi down“* (4,0 km). Verge cituje H. M. Fielda: *„waters two and a half
miles deep“*.

## S52–S53 — o rok později, kotvičky, chytili, ztratili, týdny; září, nový kabel, Newfoundland ✅
Wiki (podle Bright 1898): 10. 8. 1866 *Albany* kabel chytila, v noci
vyklouzl, *„This happened several more times“*; *Great Eastern* a *Medway*
od 12. 8.; *„more than a fortnight later, in early September 1866, … the
cable was finally retrieved“*, *„spliced to a fresh cable … and paid out to
Heart's Content, Newfoundland“*. Verge uvádí 28 nezdařených pokusů — počet
ve scénáři záměrně není. „The crews“ (víc lodí) sedí. „It came back“ =
*Great Eastern* ✅.

## S54–S55 — tentýž recept; změnil se spoj a držení polohy ✅
Verge: *„Cable repair today works more or less the same as in Field’s day…
ships now hold steady using automated dynamic positioning systems rather
than churning paddle wheels“*. Drew, slide 10: *„DGPS, dynamic
positioning“*. Kabel 1866 měl měděný vodič v gutaperče.

## S57 — „most of the traffic between continents“ ✅
ICPC: *„carry the vast majority of international data traffic“*.
TeleGeography: satelity 0,37 % mezinárodní kapacity USA.

## S20 — „hasn't caught a loose end … a little way from the break, where the cable is still intact“ ✅ (v0.5)
Doplněno podle `zpetna vazba 0.4.txt`, aby nevznikl rozpor „kabel už praskl,
a přesto ho řežou“. hackaday: loď táhne kotvičku *„a couple of nautical miles
away from the fault location“*; Verge: *„cut the cable near the break (often,
the cable will have been damaged but not cleanly severed …)“*.
