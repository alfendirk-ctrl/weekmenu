> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Schapindeling

`getBoodCat(name)` kijkt eerst in `BOOD_STERK` — een handvol aanwijzingen voor samenstellingen die de gewone regel verkeerd laat vallen ("komijnekaas" is kaas, "shoarmakruiden" is een kruidenmix) — en daarna in `BOOD_STAMMEN`.

Twee regels houden dat recht, en allebei zijn ze eerder stukgegaan:

- **Een stam van drie letters of korter moet een woord beginnen.** Zoeken op deelstring zette "Italiaanse kruiden" bij groente (er zit `ui` in kr-UI-den) en boterhammen bij vlees (boter-HAM). Langere stammen mogen wél overal staan, anders vindt "wokgroente" of "ossenworst" niets.
- **De langste treffer wint.** Anders wordt "boterham" boter en "slagroom" sla.

Stammen zijn kort gehouden zodat meervouden meelopen: `toma` pakt ook tomaten, tomaatjes en trostomaten. Gemeten over de 295 ingrediënten in de kast: **1 in Overig** (was 61).

# De boodschappenlijst vastleggen

De lijst wordt afgeleid uit de week, maar je winkelt met een lijst die stilstaat. `lijstOpmaken()` schrijft hem naar `wm_boodlijst_YYYY-MM-DD` mét een vingerafdruk van de week (`weekSlots()` — recept-id plus porties per slot). `boodVerschil()` telt hoeveel slots sindsdien afwijken; staat dat op meer dan nul, dan verschijnt de melding met "Bijwerken". `boodGroepen()` is wat het scherm toont: de vastgelegde lijst als die er is, anders live.

`S.checked` en `S.boodOverride` staan **op naam** en dus buiten die momentopname — daarom overleven je vinkjes en je handmatige correcties een bijwerking. Lees de lijst via `boodLijst()`, nooit rechtstreeks uit localStorage.

`boodTekst()` levert de platte tekst voor `kopieerBood()` en `deelBood()`, zonder de afgevinkte regels: je stuurt door wat er nog gehaald moet worden. Een koppeling met Jumbo of Albert Heijn bestaat niet — geen van beide heeft een publieke API om iets aan een boodschappenlijst toe te voegen, en de omwegen die er zijn vragen om je winkelinlog.

**Wat de lijst niet kan.** De recepten beschrijven wat er op het bord ligt, niet wat je koopt: "10 plakken komkommer" telt op tot 23 plakjes in plaats van één komkommer. En "Ei" en "Eieren" blijven twee regels — automatisch samenvoegen zou ook "rode ui" en "witte ui" samenvoegen. Beide los je per regel op met de handmatige correctie, die blijft staan.
