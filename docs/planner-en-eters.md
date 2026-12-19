> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# De volgende maaltijd

Eén kaart bovenaan de planner, boven `.planner` en los van de rest: wat eet je hierna. `volgendeMaaltijd()` loopt vanaf nu maximaal acht dagen vooruit en geeft `{wo, dag, stap, tijd, groep}` terug.

Twee dingen die makkelijk misgaan:

- **De kaart kijkt naar de échte klok en de échte week**, niet naar de week die je staat te bekijken. Daarom leest hij via `weekAt(wo)` — dat is `S.week` voor de huidige week en localStorage voor de andere, net als `rawDayCfg`. Blader je naar volgende maand, dan blijft de kaart zeggen wat er vanavond op tafel komt. `volgendeGaNaar()` zet de goede week klaar met `switchWeek` vóór `pickSlot` of `openCook`, anders wijzen die naar het verkeerde weekbestand.
- **Rijen met hetzelfde `tijd` horen bij elkaar.** Op een dag dat je apart eet zijn `ontbijt_shelley` en `ontbijt_dirk` twee borden op één moment, niet twee momenten. `groep` bevat ze allebei en de kaart zet er de initialen bij.

Wanneer een leeg slot zich meldt: een leeg **tussendoortje** nooit (dat laat je vaker bewust open), een leeg ontbijt/lunch/diner alleen **vandaag of morgen** (`stap<=1`). Dat vrijdag nog niet gevuld is hoor je van de weekplanner, niet van deze kaart. Is er in acht dagen niets te melden, dan verdwijnt de kaart.

`wanneerTekst()` plakt het dagdeel aan het moment: `vanavond`, `morgenochtend`, `vrijdagavond`. Het dagdeel komt uit `row.sub` als die er is, anders uit de categorie.

# Eters — wie er mee-eet

`S.cfg.eters` is the standing list; `wm_eters_YYYY-MM-DD` overrides it for one week. Read it through **`eters()` / `etersAt(wo)`**, never either store directly — same shape as `dayCfgAt`: the week's own choice wins, otherwise the standing list, otherwise all three. `etersEigen()` says whether this week has its own choice, which is what the week column's "Alleen deze week · Als vaste stand · Terug" line keys off. At least one eater always remains.

Everything downstream reads that one list rather than carrying its own exception:

- `slotEters` counts it (dinner = everyone, the rest = everyone but Maeve), so portions and the shopping list scale by themselves
- `kanApart()` is false unless **both** Shelley and Dirk eat along — there is nothing to split otherwise. `dayCfgAt` forces `apart:false` through it, so `rowsFor`, the stats, the generator and the export all drop the `apart:true` rows at once; the two toggles hide themselves
- **`rowWho(row)`** resolves a row's eater for this week: the `shelley` row is *the shared meal*, so with Shelley away it is simply Dirk's plate. The `voor`-filters in `recipesForRow`, `genPool` and the wizard's fixed-meal picker go through it — that is what drops `voor:"shelley"` recipes when she is not there, with no extra rule
- `rateScore` and `rateBadge` only count thumbs from people who eat along, so a dish Shelley vetoed does not block a week without her
- the image/PDF export takes its name list from `eters()`

The row ids stay `ontbijt_shelley` / `lunch_shelley` — they are in every stored week, so renaming them would break old weeks. In the data they are Shelley's; in the UI they are the shared meal.

`etersAt` is memoised in `_etersCache` because `rateBadge` asks for it once per recipe card; `render()` and `set()` clear it.

# Notities

One note per week, not per day: `S.notes.week`, in the same `wm_notes_YYYY-MM-DD` store as the (now removed) per-day notes, so it syncs and travels with the week for free. The field lives in the planner's week column as `#weeknotitie` and is written by `onWeekNote`, which schedules a sync the way `setAvondSnack` does. Old `S.notes[day].algemeen` values stay in storage but nothing reads them any more; the export lost its "Opmerkingen" column and carries the week note under the title instead.
