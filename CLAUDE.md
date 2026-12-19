# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Weekmenu Planner** — a Dutch-language single-page meal planning web app for a household of two adults and a toddler. The app plans breakfast, lunch, dinner, and snacks per person per day, auto-generates a shopping list, and supports exporting the week plan as an image or PDF.

## Running the app

No build system. Open `index.html` directly in a browser:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

There are no dependencies to install, no build step, and no dev server required. All CSS, JavaScript, and HTML are in a single file.

## Architecture

Everything lives in `index.html`. The structure within the `<script>` block:

| Section | What it does |
|---|---|
| `CONFIG` | Constants: `DAYS`, `PEOPLE`, `ROWS`, `BOOD_CATS`, `EC`/`EL`, `TIJD_OPTIES` |
| `RECIPES` | ~142 built-in recipes defined with factory functions `r(id,ebook,name,cat,time,ing,steps,srv,voor)` and `i(name,amount)` |
| `STATE & STORAGE` | Global state `S`, `lsGet`/`lsSet` wrappers, `save()`, `set(patch)` |
| `HELPERS` | `shuf`, `parseAmt`/`fmtAmt`/`fmtGetal`, `scaleAmt`, `esc`, `toast`, `avatarStack` |
| `ICONEN` | `ICONS` map of drawn 24×24 SVG paths + `ic(name,size)`. No emoji anywhere in the UI — they are not an icon system |
| `ETERS` | `ALLE_ETERS`, `etersAt`/`eters`/`eetMee`, `toggleEter`, `etersAlsVast`/`etersTerug`, `kanApart`, `rowWho` — wie er mee-eet |
| `VOLGENDE MAALTIJD` | `weekAt`, `volgendeMaaltijd`, `wanneerTekst`, `renderVolgende`, `volgendeOpenen`/`volgendeKoken` |
| `LOSSE KIEZER` | `kiesUitAlles`, `verrasOpen`/`verrasTrek`/`verrasCat`/`verrasTagToggle`, `verrasInWeek`/`verrasBekijk`, `renderVerras` |
| `WEEKAANPAK` | `aanpakAt`/`aanpakZet`/`aanpakCel`, `aanpakSlot`/`aanpakTag`/`aanpakRij`, `geenSlot`/`isGeen`, `aanpakAlsVast`/`aanpakWis` — tags op de week vóór de generator |
| `DAGINSTELLINGEN` | `dayCfgAt`/`dayCfg`/`setDayCfg`, `rowsFor`, `clearDay` — per-day plan / apart / maxTijd |
| `INGREDIËNTEN` | `ingKey` (normaliseert een naam), `ingKeys` (per recept) — basis voor het hergebruik in de generator |
| `TAGS` | `autoTags`/`eigenTags`/`tagsOf`, `alleTags`, `heeftTags`, `tagSel`/`tagToggle`/`tagWis`, `tagsZet`, `tagVoegToe`/`tagHaalWeg`, `renderTagFilter`, `tagStand` |
| `WAARDERINGEN` | `rateOf`, `setRating`, `rateScore`, `rateBadge` |
| `RESTJES` | `makeLeftover`, `isLeftover`, `leftoverCounts`, `leftoverSources` |
| `ACTIONS` | `pickSlot`, `assignRecipe`, `clearSlot`, `saveCustomRecipe`, `boodschappen`, `lijstOpmaken`, `runAutofill`, `exportWeekImg`/`exportBoodImg`, `doImport` (IG/Gemini), `saveForm` |
| `KOOKMODUS` | `openCook`/`closeCook`, `cookGo`, `stepSeconds`, `cookStartTimer`, `renderCookMode` |
| `PORTIES` | `basisPorties`, `rcPorties`/`setRcPorties`, `slotEters`/`slotPorties`/`setSlotPorties`, `scaleAmt` |
| `RONDLEIDING` | `TOUR` (13 steps), `tourStart`, `tourGa`, `tourKlaar`, `tourOverslaan`, `tourMarkeer`, `renderTour` |
| `RENDER` | `render()` + per-view/modal render functions (`renderPlanner`, `renderRecepten`, `renderLossePagina` → `renderSnacks`/`renderMealpreps`, `renderBoodschappen`, `renderPicker`, `renderDetail`, `renderLeftoverPick`, `renderAddSheet`, `renderWizard`) |

### State management pattern

```js
// Single global state object
let S = { view, activeDay, week, custom, notes, checked, cfg, ... };

// Mutations always go through set():
function set(patch) { Object.assign(S, patch); save(); render(); }

// render() fully replaces app innerHTML on every state change
function render() { document.getElementById("app").innerHTML = `...`; }
```

Because `render()` throws away the DOM, a focused field would lose its text mid-typing. `render()` therefore snapshots the focused `INPUT`/`TEXTAREA` (`veldSelector` → `#id` or first class, plus value and selection range) and restores value, focus and caret afterwards. **Any field the user types in needs a stable `id`** — `#snack-weekend`, `#weeknotitie`, `#zoek-recepten`, `#zoek-weekendsnack`, `#zoek-mealprep`, `#zoek-slot`, `#zoek-vaste`, `#zoek-wissel`, `#aanpak-url`, `#aanpak-naam`, `#aanpak-sub` — otherwise the selector matches the wrong element after a rerender. For the same reason `syncPush` never calls `render()`; it repaints the one sync button through `syncStatus()`.

### Data model

- `S.week` — object keyed by day (`ma`–`zo`), then by row id (e.g. `diner`, `lunch_shelley`). Each value is a recipe object or `null`.
- `S.custom` — user-added recipes (persisted to `localStorage` key `wm_custom_v2`)
- `S.cfg.apartEten` — the household default for eating separately, toggled in the planner's week column. `dayCfgAt` falls back to it for any day that has no explicit `apart` value, so a per-day choice always wins. A one-time migration (`wm_apart_migrated_v1`) turns it on for anyone whose stored weeks contain a genuinely split breakfast or lunch, so upgrading does not silently hide Dirk's meal.
- `S.dayCfg` — per-day settings for the week being viewed, persisted to `wm_daycfg_YYYY-MM-DD`: `{plan, apart, maxTijd}`. `plan` defaults to true, `apart` falls back to `S.cfg.apartEten`, `maxTijd` is `0|15|30|45` (0 = no limit). Read it through `dayCfgAt(wo,day)`, never directly — it resolves the defaults and reads other weeks from localStorage. There are no cooking modes any more.
- `ROWS` — 8 rows; each has `id`, `cat`, `who`, `tijd`, and optionally `sub`, `free`, `apart`. `tijd` is a target time in minutes after midnight; it plans nothing and is never displayed — it only orders the day for the next-meal card. **Which rows a day actually has is `rowsFor(day, wo)`, not `ROWS`** — rows with `apart:true` (`ontbijt_dirk`, `lunch_dirk`) only exist on days where separate eating is on, and `free:true` (`snack_avond`) is a text field, not a slot. So a day has 5 fillable slots normally and 7 when eating separately. **A row's `who` is not `row.who` but `rowWho(row)`** — see Eters below. Everything that counts slots — stats, dots, shopping list, generator — must go through `rowsFor`.
- `S.tags` — `{[rcId]: ["flatbread", …]}`, persisted to `wm_tags_v1`. Zie Tags.
- `S.ratings` — `{[rcId]: {shelley:1|-1, dirk:…, maeve:…}}`, persisted to `wm_ratings_v1`. Two thumbs down and the generator skips the recipe.
- **Leftovers** — a leftover slot is a reference, not a copy: `{id:"lo_<srcId>", leftoverOf:<srcId>, ingredients:[]}`. `boodschappen()` therefore skips it and instead multiplies the source recipe's amounts by `1 + aantal restjesdagen`.
- `S.rcServings` — `{[rcId]: n}`, persisted to `wm_servings_v1`: what a recipe's written amounts are *for*. See below.

### Portions

Two different numbers, and mixing them up is the bug this model exists to prevent:

- **What the recipe is written for** — `rcPorties(rc)`: `S.rcServings[rc.id]` if the user corrected it, otherwise `rc.servings`, otherwise 2. Editable from the recipe detail; `setRcPorties` writes it.
- **How many people are eating this slot** — `slotPorties(day,rowId)`: `rc.porties` stored on the slot itself if set, otherwise `slotEters(day,rowId)` — 3 for dinner, 1 for an `apart:true` row or Shelley's own row on a separate-eating day, otherwise household minus one. `setSlotPorties` writes it onto the slot, so the same recipe can be cooked for two on Tuesday and six on Saturday.

`scaleAmt(amt, van, naar)` parses the amount with `parseAmt`, multiplies by `naar/van` and re-renders it with `fmtAmt`; it returns the string untouched when there is no number at all (`n.s.`, `handje`). See Hoeveelheden below. The old fixed `HH = 3` is gone — `basisPorties()` is simply `eters().length` (`S.cfg.huishouden` had no UI and would have silently beaten the visible chips, so it is no longer read). The shopping list and recipe detail both scale through this pair, never through a constant.

### De volgende maaltijd

Eén kaart bovenaan de planner, boven `.planner` en los van de rest: wat eet je hierna. `volgendeMaaltijd()` loopt vanaf nu maximaal acht dagen vooruit en geeft `{wo, dag, stap, tijd, groep}` terug.

Twee dingen die makkelijk misgaan:

- **De kaart kijkt naar de échte klok en de échte week**, niet naar de week die je staat te bekijken. Daarom leest hij via `weekAt(wo)` — dat is `S.week` voor de huidige week en localStorage voor de andere, net als `rawDayCfg`. Blader je naar volgende maand, dan blijft de kaart zeggen wat er vanavond op tafel komt. `volgendeGaNaar()` zet de goede week klaar met `switchWeek` vóór `pickSlot` of `openCook`, anders wijzen die naar het verkeerde weekbestand.
- **Rijen met hetzelfde `tijd` horen bij elkaar.** Op een dag dat je apart eet zijn `ontbijt_shelley` en `ontbijt_dirk` twee borden op één moment, niet twee momenten. `groep` bevat ze allebei en de kaart zet er de initialen bij.

Wanneer een leeg slot zich meldt: een leeg **tussendoortje** nooit (dat laat je vaker bewust open), een leeg ontbijt/lunch/diner alleen **vandaag of morgen** (`stap<=1`). Dat vrijdag nog niet gevuld is hoor je van de weekplanner, niet van deze kaart. Is er in acht dagen niets te melden, dan verdwijnt de kaart.

`wanneerTekst()` plakt het dagdeel aan het moment: `vanavond`, `morgenochtend`, `vrijdagavond`. Het dagdeel komt uit `row.sub` als die er is, anders uit de categorie.

### Tags

Labels naast de categorie, bedoeld om de kast te versmallen ("flatbread", "vriezer", "snel").

Ze staan **niet op het recept** maar in een eigen opslag op recept-id (`S.tags`, `wm_tags_v1`). Dat is het hele punt: zo kun je ook een ingebouwd recept uit een kookboek een tag geven zonder de `RECIPES`-array aan te raken, en overleven tags het bewerken van een recept.

Eén tag is **afgeleid en niet te wissen**: alles met `ebook > 0` draagt `AUTO_TAG` (`"Broodje Dunner"`). Die wordt nergens opgeslagen — `autoTags()` rekent hem uit — dus hij klopt altijd en kost niets. `tagsZet()` weigert hem op te slaan, ook als je hem met de hand intypt.

- Lees de tags van een recept met **`tagsOf(rc)`** (afgeleid + eigen, ontdubbeld op `tagKey` = lowercase). `eigenTags(rc)` is alleen het opgeslagen deel — dat is wat de formuliervelden tonen.
- **`heeftTags(rc, sel)`** is de filtertoets, en die is **EN**: twee tags aanvinken betekent "allebei", want je gebruikt ze om te versmallen.
- `renderTagFilter(waar, lijst)` tekent de chiprij en verdwijnt vanzelf als er niets te filteren valt. `waar` is een sleutel in `S`: `recTags` (receptenkast), `losseTags` (snacks en mealpreps) of `pickTags` (de slotkiezer).

De **slotkiezer** filtert binnen de kandidaten voor dát slot, dus de chiprij toont alleen tags die daar voorkomen. `pickSlot` zet `pickTags` leeg bij het openen — een filter uit de vorige maaltijd hoort niet door te werken.

In de **generator** werkt een tagkeuze als de maximale kooktijd: `wizGenPreview` versmalt de pool voor een vakje met een `t:`-tag, maar **valt terug op de hele pool als er voor dat slot niets met die tags is** — liever een ander recept dan een leeg bord. De tag zet je per vakje in stap 0 van de wizard (zie Weekaanpak).

`S.wiz` wordt **niet opgeslagen**. De tags op de recepten zelf staan wél vast (`wm_tags_v1`); de tags op de vakjes van een week staan in `wm_aanpak_…`.

Beheren kan op drie plekken: het **receptdetail** (chips met een kruisje plus een invoerveld — werkt voor élk recept, ook die uit een kookboek), het **handmatige formulier** en de **importpreview** (allebei één veld met komma's). De laatste twee schrijven via `tagsZet(rc.id, …)` ná het samenstellen van het recept, want pas dan is het id bekend. Het veld in het detail heet `#tag-nieuw` — een stabiel id, anders wist een hertekening wat je aan het typen bent.

### Wat zal ik eten? — de losse kiezer

Een zwevende knop rechtsonder (`.zweef`), op elk scherm, die `renderVerras()` opent. Hij staat **bewust nergens aan vast**: niet aan de kaart met de volgende maaltijd, niet aan de slotkiezer, en hij schrijft uit zichzelf niets in de week. `S.verras` = `{cat, tags, rc, gehad}`; `gehad` is de laatste 30 getoonde recepten, zodat "nog eens" ook echt iets anders geeft en pas opnieuw begint als de pool op is.

`kiesUitAlles(cat, tags, gehad)` trekt uit **`ALL()`** — alle categorieën, inclusief snacks en mealpreps, zonder persoonsfilter. Daarom gebruikt hij **bewust niet `genScore`**: die beloont ingrediënten die je toch al koopt en straft elke nieuwe regel op de boodschappenlijst. Binnen één categorie scheelt dat weinig, maar over de hele kast wint dan altijd het recept met de kortste lijst — gemeten kwam er veertig keer achter elkaar een tussendoortje uit. De scoring hier is: random, min wat je de laatste vier weken at, min wat deze week al op het menu staat, plus de duimpjes (en −50 bij twee omlaag), daarna willekeurig uit de top 5.

Inplannen is een losse handeling: `verrasInWeek()` zet het recept in het slot van **vandaag** dat bij zijn categorie hoort (`CAT_SLOT`). Een weekendsnack of mealprep hoort bij geen slot, dus dan verschijnt die knop niet maar wel de uitleg waarom.

De knop verbergt zichzelf zodra er een venster open staat (`modalOpen()`, die `S.verras` meetelt) en `.app` heeft onderaan extra ruimte zodat hij de laatste kaart in een lijst niet afdekt.

### Losse categorieën — snacks en mealpreps

`LOSSE_CATS = ["weekendsnack","mealprep"]`, getoetst met `losseCat(c)`. Dit zijn recepten die bij geen enkel maaltijdslot horen: ze krijgen een eigen tab en blijven daardoor **vanzelf** buiten de receptenkast, de slotkiezer, de generator en de boodschappenlijst. Er is geen apart uitsluitingssysteem — twee filters doen het werk: `ALL().filter(rc=>!losseCat(rc.category))` in `renderRecepten` en `if(losseCat(rc.category))return false;` in `genPool`. Een derde categorie toevoegen is die array uitbreiden plus een regel in `LOSSE_PAGINA`.

Beide pagina's zijn dezelfde functie: `renderLossePagina(cat)`, gestuurd door `LOSSE_PAGINA[cat]` (titel, uitleg, placeholders, en de `S`-sleutel waar de zoekterm in staat — `snackSearch` / `prepSearch`). Het zoekveld heet `#zoek-<cat>`.

Bij een import kies je in de preview de **bestemming** ("Waar komt het te staan": Recepten / Snacks / Mealpreps) los van het maaltijdtype. Dat gaat via `setImportWaar`, dat net als `setFormVoor` **niet** door `render()` loopt: een rerender zou de correcties wissen die je net in de naam- en ingrediëntenvelden hebt getypt. Het maaltijdveld wordt daarom verborgen, niet weggehaald — flip je terug naar Recepten, dan staat je keuze er nog. `saveCustomRecipe` springt na het opslaan naar `snacks` of `mealpreps`, anders lijkt het toegevoegde recept verdwenen.

### Eters — wie er mee-eet

`S.cfg.eters` is the standing list; `wm_eters_YYYY-MM-DD` overrides it for one week. Read it through **`eters()` / `etersAt(wo)`**, never either store directly — same shape as `dayCfgAt`: the week's own choice wins, otherwise the standing list, otherwise all three. `etersEigen()` says whether this week has its own choice, which is what the week column's "Alleen deze week · Als vaste stand · Terug" line keys off. At least one eater always remains.

Everything downstream reads that one list rather than carrying its own exception:

- `slotEters` counts it (dinner = everyone, the rest = everyone but Maeve), so portions and the shopping list scale by themselves
- `kanApart()` is false unless **both** Shelley and Dirk eat along — there is nothing to split otherwise. `dayCfgAt` forces `apart:false` through it, so `rowsFor`, the stats, the generator and the export all drop the `apart:true` rows at once; the two toggles hide themselves
- **`rowWho(row)`** resolves a row's eater for this week: the `shelley` row is *the shared meal*, so with Shelley away it is simply Dirk's plate. The `voor`-filters in `recipesForRow`, `genPool` and the wizard's fixed-meal picker go through it — that is what drops `voor:"shelley"` recipes when she is not there, with no extra rule
- `rateScore` and `rateBadge` only count thumbs from people who eat along, so a dish Shelley vetoed does not block a week without her
- the image/PDF export takes its name list from `eters()`

The row ids stay `ontbijt_shelley` / `lunch_shelley` — they are in every stored week, so renaming them would break old weeks. In the data they are Shelley's; in the UI they are the shared meal.

`etersAt` is memoised in `_etersCache` because `rateBadge` asks for it once per recipe card; `render()` and `set()` clear it.

### iPhone-widget

`widgetScript(hid)` bouwt een Scriptable-script (menu van vandaag + volgende maaltijd) dat de sync-rij via de Supabase REST-API leest. De sync-code is het enige geheim: het script gaat via `kopieerWidgetScript()` (knop in het sync-venster) naar het klembord en staat **nooit** in de repo. De rijen-lijst in het script spiegelt `ROWS`; wijzig je die, pas dan ook het script aan.

### Notities

One note per week, not per day: `S.notes.week`, in the same `wm_notes_YYYY-MM-DD` store as the (now removed) per-day notes, so it syncs and travels with the week for free. The field lives in the planner's week column as `#weeknotitie` and is written by `onWeekNote`, which schedules a sync the way `setAvondSnack` does. Old `S.notes[day].algemeen` values stay in storage but nothing reads them any more; the export lost its "Opmerkingen" column and carries the week note under the title instead.

### Onboarding tour

`TOUR` is a flat array of 13 steps, each `{titel, tekst, icoon, markeer?, doe?}` — `markeer` is a CSS selector to ring, `doe` runs before the step renders (switch view, open a sheet). `S.tour` holds the index, `null` when closed; `wm_tour_v1` remembers that it has been seen and the tour auto-starts 600 ms after the first render only when that key is absent. It can be restarted from the sync sheet.

The tour deliberately does **not** go through `modalOpen()`: the page must stay scrollable so `tourMarkeer()` can bring the ringed element into the free space above the card. Layering is scrim (z 150, `pointer-events:none`) → `.tour-uitgelicht` (151) → `.tour` card (153), and `body.tour-actief .app{padding-bottom:70vh}` so even the last element on the page can scroll clear of the card. When touching any of this, verify on iPhone-size: the ring must never sit behind the card.

### Weekaanpak — de week met tags

De wizard (“Plan de week”) opent op **stap 0**: alle dagen onder elkaar, drie vakjes per dag (ontbijt, lunch, diner) en een bak met tags. Je tikt een tag aan en daarna de vakjes (op een computer kun je ook slepen); een vakje met diezelfde tag nogmaals aantikken wist hem. Wat leeg blijft vult de generator. Een dag aan/uit zet je met een tik op de dagnaam. **De wizard heeft drie stappen: 0 (week & tags) → 2 (“Wil je iets vastzetten?”, de vaste maaltijden, mag je overslaan) → 4 (het voorstel, met “Week inplannen”).** De stapnummers 1, 3 en 5 bestaan niet meer: de tijd-per-dag-stap, de generatoropties en tagfilter (`S.wiz.reuse` en `useRatings` staan nu altijd aan, `S.wiz.tags` is weg) en de “wat heb je al in huis”-controle zijn eruit gehaald omdat het scherm te vol werd. De maximale kooktijd per dag zet je nog wel in de planner (“Max. kooktijd” in de dagweergave); wat je al in huis hebt vink je af op de boodschappenlijst zelf.

- Opslag: `{slots:{"ma_ontbijt":"prep","do_lunch":"kant","za_diner":"t:flatbread"}, prep:{ontbijt:{url,naam}}}`. Vaste stand in `S.cfg.aanpak`, per week te overrulen in `wm_aanpak_YYYY-MM-DD` — hetzelfde patroon als eters. Lees via `aanpakAt(wo)`, nooit rechtstreeks; die is tolerant voor een leeg of ouder formaat. Schrijven gaat per week (`aanpakZet(wo,…)`), want de wizard kan twee weken tonen.
- **Soorten tag.** `prep` is **een link, geen recept uit de kast**: bij de eerste mealprep-tik vraagt een formulier (`#aanpak-url`, `#aanpak-naam`) om een URL en een optionele naam, één keer per maaltijdsoort per week (`aanpakPrep`, `aanpakPrepBewaar`). Die zet de generator als `prepSlot` — een `geen:"prep"`-slot met `link` en zonder ingrediënten — op alle vakjes met die tag, dus ook niets op de boodschappenlijst; de planner en de volgende-maaltijdkaart tonen er een linkknop bij. Een oudere opslag met een recept-id (`prep:{ontbijt:<rcId>}`) wordt nog gelezen. Tik op de kolomkop (Ontbijt/Lunch/Diner) om de gekozen tag op alle geplande dagen te zetten, of hem er weer af te halen als hij er al overal staat (`aanpakKolom`). `kant`/`werk` zijn geen recept maar een slot met `geen:"kant"|"werk"` (`geenSlot`, `isGeen`): zonder ingrediënten, dus vanzelf niet op de boodschappenlijst, wel een gevuld slot in planner en volgende-maaltijdkaart; `pickSlot` opent daar de kiezer, en de slotkiezers bieden ze bij lunch ook los aan. `t:<tag>` laat de generator voor dat vakje uit recepten met die tag kiezen (`heeftTags`, valt terug op de hele pool als er niets is) — ook bij het opnieuw trekken van één slot, en een bestaand recept zonder die tag wordt vervangen.
- **`custom`** (“Custom”) is een eigen invulling met een subtitel, zonder recept: opgeslagen als `"c:<subtitel>"` in `slots`, gemaakt met `customSlot` (`geen:"custom"`, de subtitel is de `name` van het slot, of “Custom” als je niets invult). Tik je met Custom geselecteerd op een vakje of op een kolomkop, dan vraagt een formulier (`#aanpak-sub`, `S.aanpakCustom`) om de subtitel; tik je op een bestaand Custom-vakje, dan wijzig je hem. In het raster staat “Custom” met de subtitel eronder. Ook de slotkiezers (planner en wizard) hebben een “Custom…”-knop op elke rij, via `prompt()`. Geen ingrediënten, dus niets op de boodschappenlijst.
- **`leeg`** (“Leeg laten”) houdt een vakje bewust leeg: `wizGenPreview` zet het op `null`, ook als er eerder iets stond, en `wizRerollSlot` laat het met rust. Wat het voorstel daarna inplant overschrijft de oude inhoud met `null`, dus het slot is echt leeg. De volgende-maaltijdkaart meldt een leeg diner van vandaag of morgen nog steeds als “Nog niets gekozen”.
- **Welke rij**: `aanpakRij` kiest Dirks rij bij apart eten, anders de gedeelde; Shelleys eigen bord blijft aan de generator.
- **De wizard plant standaard voor de week erop** (`wizStart` zet `S.wiz.weeks=[1]`; “Deze week erbij” staat onder het raster). Daarom neemt `recentlyUsed(n, basis)` de te plannen week als vertrekpunt — anders telt de lopende week niet mee als “vorige week” en komt het diner van deze week gewoon terug — en `slotEters(day,rowId,wo)` rekent voor de gekozen week. Na “Week inplannen” springt de weergave naar die week.
- In `wizGenPreview` gaat de aanpak vóór wat er al stond maar na een vastgezet slot (`S.wiz.locks`); `S.wiz.vasteRc` gaat erboven. Vakjes zonder tag veranderen niet tot je “Opnieuw” drukt.
- De bak toont de vaste tags plus `alleTags()` — de tags die je ook in de receptenkast en de generator gebruikt. De geselecteerde tag staat in `S.aanpakTag` en wordt niet bewaard.

### The week generator

`wizGenPreview(force)` scores candidates instead of drawing blindly from a shuffled pile (`genScore` / `genTake` / `genPool`):

- ingredient overlap with what's already planned `+0.9` per shared ingredient (max 3), `−0.15` per new one (max 6) (toggle: `S.wiz.reuse`). Capped on purpose: uncapped, the recipe with the shortest list always won and the same dishes cycled
- recipes eaten in the last 8 weeks (`recentlyUsed`, weighted 1 → 0.15 by age) `−2.6` each; a repeated first word of the name (`naamStam`, "Kip …") within the week `−1.2` — without this the reuse scoring returns the same week every week
- ratings `±2.5` per thumb, `−50` at two thumbs down (toggle: `S.wiz.useRatings`)
- `−100` for anything already used this week, so a week never repeats itself
- noise `0–2.2`; the winner is drawn at random from the top 6, otherwise every week would be identical

Days that are off (`plan:false`) are skipped entirely; `maxTijd` filters the candidate pool by `parseInt(rc.time)` but falls back to the full pool rather than leaving a slot empty.

Slots can be pinned (`S.wiz.locks`, keyed `"<wo>_<day>_<rowId>"`); pinned slots survive regeneration and count as context for the rest of the week. The wizard opens on step 0 (`wizStart()`); the proposal (step 4) is generated when you leave step 2, and from the proposal you can jump back to steps 0 and 2.

Diversity, measured over 12 simulated weeks: 55 unique dinners (was 40), 0 dinners repeated from the previous week (was 7/84). Earlier measure over 8 weeks (before the mealprep slot was dropped): ~93 unique ingredients per week with reuse on vs ~111 off, 36 unique dinners across those weeks, 4/49 dinners repeated from the week before, 0 repeats within a week.

### Key constants

- `HH_DEFAULT = 3` — last-resort household size; read it through `basisPorties()`, which counts `eters()`
- `DAYS = ["ma","di","wo","do","vr","za","zo"]`
- `PEOPLE = { shelley, dirk, maeve }` each with `label`, `sub`, `color` (CSS var), `initial`
- localStorage keys: `wm_week_YYYY-MM-DD`, `wm_notes_YYYY-MM-DD`, `wm_daycfg_YYYY-MM-DD` and `wm_eters_YYYY-MM-DD` (keyed by that week's Monday), `wm_custom_v2`, `wm_check_v2`, `wm_cfg_v2`, `wm_ratings_v1`, `wm_servings_v1`, `wm_snackavond_v1`, `wm_boodOver_v1`, `wm_tags_v1`, `wm_tour_v1`, `wm_geminikey_v1` and `wm_theme_v1` (both device-local, never synced)

### External dependencies (CDN, no npm)

- `html2canvas` — screenshot the planner for image export
- `jsPDF` — PDF export
- Google Fonts: Bricolage Grotesque, Hanken Grotesk, Space Mono, Instrument Serif
- **Anthropic Claude API** — called directly from the browser in `doImport()` to extract recipes from Instagram captions. Requires an API key; the user must supply it (there's no backend).

### Instagram-import

`igFetchCaption` haalt het bijschrift **niet** meer zelf op. De browser mag Instagram niet aanroepen (CORS) en de publieke CORS-proxy's waar dit op leunde zijn dood — gemeten met `ig-probe`: 403, 429 of 522. In plaats daarvan roept de app de Edge Function `ig-import` aan met `{url, household_id, alleen_bijschrift:true}`, die het bijschrift teruggeeft zonder iets op te slaan. Het extraheren tot een recept blijft in de browser, met de key van de gebruiker.

`plakLink` leest het klembord en importeert in één tik: er staat een knopje voor in de kop van de planner (het plak-icoon, naast thema en wolk) en een knop bovenaan het Instagram-tabblad. Dat is de route die het zonder Opdrachten doet — Instagram → Kopieer link → knop. Safari mag het klembord alleen op een gebruikersgebaar lezen, dus dit hangt aan een knop en niet aan het opstarten. `verwerkGedeeld()` doet hetzelfde vanaf `?ig=<link>` in het adres, voor wie het wél via een Shortcut wil.

De functie haalt het bijschrift rechtstreeks bij Instagram op. Dat werkt alleen met een **iPhone-Safari-User-Agent**; met desktop-Chrome komt er een pagina zonder bijschrift terug. Dat is geen detail maar de hele crux — verander die constante niet zonder `ig-probe` opnieuw te draaien.

Microlink staat ernaast als vangnet, en alle routes lopen parallel: het eerste bruikbare bijschrift wint. Twee dingen bewaken die race. `extractCap` geeft `null` zodra het antwoord JSON blijkt en er geen bruikbare `description` in staat — anders viel die JSON door naar de platte-tekst-tak en werd het hele blok als bijschrift doorgegeven. En een kandidaat telt pas mee vanaf **60 tekens**: een accountnaam of paginatitel haalt die drempel niet, zodat een snelle maar lege spiegeldienst de echte route niet aftroeft.

### Gemini-aanroepen vanuit de browser

De modellenlijst wordt een dag bewaard in `wm_models_v1` (per key, nooit gesynchroniseerd). Die werd bij élke import opgehaald — een volle rondgang naar Google voordat er iets kon gebeuren, terwijl de lijst hooguit een paar keer per jaar verandert. Een `404` op een model gooit de bewaarde lijst weg, zodat een ingetrokken model niet blijft plakken.

`doImport` loopt de modellen langs die de key mag gebruiken. Een model dat niet
op tijd antwoordt of onbereikbaar is laat de rest **niet** vallen: dat wordt
onthouden in `lastErr` en de lus gaat door naar het volgende. Pas na het laatste
model volgt een melding. Wachttijd is 90 s voor tekst en 120 s voor foto's —
mobiel internet plus een groot bijschrift haalde de oude 45 s niet.

### Hoeveelheden

Eén parser, drie functies, en alles wat met hoeveelheden rekent gaat erdoorheen:

- **`parseAmt(a)`** → `{n, eh, ruw, smaak}`. Splitst "300 g", "½ el", "1½ blikje", "2" en "n.s." in een getal en een eenheid. **`½ ¼ ¾ ⅓ ⅔ ⅛` tellen als getal** — 47 ingrediënten in de kast staan zo genoteerd en die schaalden vroeger niet mee, want de oude regex zocht naar een cijfer. `EENHEID_ALIAS` maakt van `gram`/`gr` één `g`, zodat het optelt. `smaak` markeert "n.s.", "snufje" en "naar smaak": daar valt niets aan te rekenen.
- **`fmtAmt(n, eh)`** → tekst. `g` en `ml` rond je op hele getallen af (geen 487½ g), andere maten op één decimaal, en **alles zonder maat naar boven op een heel getal** — anderhalf ei bestaat niet in de winkel.
- **`fmtGetal(n)`** schrijft 0,5 als `½`, net zoals de recepten dat doen.

`boodschappen()` **telt op per eenheid** in `it.delen`. Daarvoor werden losse tekstjes naast elkaar gezet ("70g + 40g + 120g + 60g") en verdwenen twee gelijke hoeveelheden zelfs helemaal, doordat er op de tekst werd ontdubbeld. Wat geen getal heeft (`handje`) blijft los in `it.los` staan; `it.amount` is de regel die je ziet.

### Schapindeling

`getBoodCat(name)` kijkt eerst in `BOOD_STERK` — een handvol aanwijzingen voor samenstellingen die de gewone regel verkeerd laat vallen ("komijnekaas" is kaas, "shoarmakruiden" is een kruidenmix) — en daarna in `BOOD_STAMMEN`.

Twee regels houden dat recht, en allebei zijn ze eerder stukgegaan:

- **Een stam van drie letters of korter moet een woord beginnen.** Zoeken op deelstring zette "Italiaanse kruiden" bij groente (er zit `ui` in kr-UI-den) en boterhammen bij vlees (boter-HAM). Langere stammen mogen wél overal staan, anders vindt "wokgroente" of "ossenworst" niets.
- **De langste treffer wint.** Anders wordt "boterham" boter en "slagroom" sla.

Stammen zijn kort gehouden zodat meervouden meelopen: `toma` pakt ook tomaten, tomaatjes en trostomaten. Gemeten over de 295 ingrediënten in de kast: **1 in Overig** (was 61).

### De boodschappenlijst vastleggen

De lijst wordt afgeleid uit de week, maar je winkelt met een lijst die stilstaat. `lijstOpmaken()` schrijft hem naar `wm_boodlijst_YYYY-MM-DD` mét een vingerafdruk van de week (`weekSlots()` — recept-id plus porties per slot). `boodVerschil()` telt hoeveel slots sindsdien afwijken; staat dat op meer dan nul, dan verschijnt de melding met "Bijwerken". `boodGroepen()` is wat het scherm toont: de vastgelegde lijst als die er is, anders live.

`S.checked` en `S.boodOverride` staan **op naam** en dus buiten die momentopname — daarom overleven je vinkjes en je handmatige correcties een bijwerking. Lees de lijst via `boodLijst()`, nooit rechtstreeks uit localStorage.

`boodTekst()` levert de platte tekst voor `kopieerBood()` en `deelBood()`, zonder de afgevinkte regels: je stuurt door wat er nog gehaald moet worden. Een koppeling met Jumbo of Albert Heijn bestaat niet — geen van beide heeft een publieke API om iets aan een boodschappenlijst toe te voegen, en de omwegen die er zijn vragen om je winkelinlog.

**Wat de lijst niet kan.** De recepten beschrijven wat er op het bord ligt, niet wat je koopt: "10 plakken komkommer" telt op tot 23 plakjes in plaats van één komkommer. En "Ei" en "Eieren" blijven twee regels — automatisch samenvoegen zou ook "rode ui" en "witte ui" samenvoegen. Beide los je per regel op met de handmatige correctie, die blijft staan.

### Export

`exportWeekImg(type)` bouwt een losse tabel in een element buiten beeld en laat html2canvas daar een foto van maken. Twee dingen houden dat overeind, en allebei zijn ze eerder stukgegaan:

- **html2canvas 1.4.1 kent `oklch()` niet.** Het gooit een fout op elke kleurwaarde die het niet herkent — dus op dit hele themabestand. De exportkaart zet daarom zelf een hex `color` (dat plugt in één keer ook `border-color`, `text-decoration-color`, `caret-color` en `outline-color`, want die staan op `currentColor`), én `kleurenTijdelijkPlat()` zet de achtergrond en kleur van `<html>` en `<body>` tijdens de export om naar exact dezelfde kleur in `rgb()` — die twee leest html2canvas namelijk altijd, ook als je maar één los element fotografeert. `naarRgb()` rekent dat via het canvas, dus het is dezelfde verf en je ziet er niets van. Zet je hier een kleur in een token neer, dan valt de export om.
- **De rijen komen niet uit `rowsFor`.** De export leest de rij-id's rechtstreeks, dus een nieuwe rij moet je hier met de hand toevoegen. Zo verdween Dirks lunch: het ontbijt splitste wel en de lunch niet.

Een dag met `plan:false` krijgt één regel "Niet gepland" in plaats van vier streepjes. De weeknotitie en de weekendsnack staan onder de titel, de namenlijst komt uit `eters()`.

### CSS design tokens

All colors are OKLCH custom properties on `:root`. Roles, not names: `--canvas`/`--surface`/`--surface-2`/`--surface-3`, `--line`/`--line-2`, `--ink`/`--ink-2`/`--ink-3`, one `--accent` (+`-hover`/`-on`/`-soft`/`-line`), semantics `--ok`/`--warn`/`--err`, and the three people as *data* hues `--p-shelley`/`--p-dirk`/`--p-maeve`. Type scale `--t-2xs … --t-3xl` (fixed rem, ratio ~1.2), spacing `--s-1 … --s-10`, radii `--r-*`. Never hardcode a hex.

Rules this stylesheet holds itself to (from the `impeccable` craft floor):

- **no emoji as icons** — use `ic("name")`
- **no eyebrow/kicker above a heading** — the heading carries itself
- **no colored `border-left` over 1px** on cards or rows
- **no stack of identical icon+heading+text cards** as page structure — the day view is a list with hairlines
- monospace (`--num`) only for measurement: times, dates, counts, quantities — with `tabular-nums`
- browser surfaces are themed: `::selection`, `caret-color`, `:focus-visible`, scrollbars
- every interactive element has hover / focus / active / disabled

### Themes

Three states, per the token pattern: bare `:root` carries the complete light palette, `@media (prefers-color-scheme:dark)` guarded as `:root:not([data-theme="light"])` redefines **only the tokens**, and `:root[data-theme="dark"]` redefines them again so an explicit choice wins in both directions. Never declare a color solely inside a media or `[data-theme]` block — it would not apply in the un-stamped "system" state.

`S` does not hold the theme; `wm_theme_v1` does (`auto` | `light` | `dark`), applied by `applyTheme()` before the first render. The dark palette is composed, not inverted: accents move *up* in lightness so they still read on a dark ground, and `--on-person` flips from white to near-black because the person hues get lighter.

Measured with a canvas-based sRGB conversion (`scratchpad/dark.js`) across eleven foreground/background pairs: both themes pass WCAG AA on all of them.

### Responsive

One breakpoint that matters: **900px**. Below it, bottom nav and one day at a time. Above it, the nav becomes a left sidebar and `.planner` becomes a two-column grid — week rail plus summary on the left (`.railcol`, sticky), the selected day on the right. `.railcol{display:contents}` on mobile so the single "Plan de week" button can be reordered instead of duplicated. A second breakpoint at 1280px widens the content and the rail. `.meal` switches to a stacked grid under 560px so the slot label sits above the recipe name.

## Adding or editing recipes

Built-in recipes use the `r()` factory. To add a new one, append to the `RECIPES` array:
```js
r(id, ebook, "Name", "category", "time", [i("ingredient","amount"), ...], ["step 1", ...], servings, "voor")
```
- `category`: `"ontbijt"` | `"lunch"` | `"diner"` | `"tussendoortje"` | `"weekendsnack"` | `"mealprep"` (die laatste twee staan in `LOSSE_CATS` — zie hieronder)
- `voor`: `"dirk"` | `"shelley"` | `"beiden"`
- `ebook`: 1–7 for existing ebooks, `0` for custom recipes
- `id`: must be unique across the array
