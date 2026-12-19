# CLAUDE.md

Richtlijnen voor Claude Code in deze repository. Dit bestand bevat alleen de kern. De uitgebreide achtergrond, met de bugs die al eens zijn opgelost en hoe dat gemeten is, staat in `docs/`. **Lees het bijbehorende docs-bestand voordat je aan een onderdeel werkt.**

## Wat dit is

**Weekmenu Planner** is een Nederlandstalige single-page app voor de maaltijdplanning van een huishouden met twee volwassenen en een peuter. De app plant ontbijt, lunch, diner en tussendoortjes per persoon per dag, maakt een boodschappenlijst en exporteert de week als afbeelding of PDF.

**Deze repo is publiek.** Zet geen persoonsgegevens in code of docs, zoals gezondheid, leeftijden, adressen of e-mailadressen. De sleutels `shelley`, `dirk` en `maeve` zijn technische id's en blijven staan.

## Draaien

Er is geen build en er zijn geen dependencies. Alles staat in `index.html`. Open dat bestand gewoon in een browser. Externe libraries komen via een CDN (html2canvas, jsPDF, Google Fonts). Recepten importeren gaat via de Gemini API met een eigen key van de gebruiker.

## Opbouw van `index.html`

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

Details over state, datamodel en constanten: `docs/architectuur.md`

## Regels die je niet mag breken

1. **Muteer state alleen via `set(patch)`.** `render()` vervangt de hele DOM. **Elk invoerveld heeft een stabiel `id` nodig**, anders verlies je tekst en cursor bij een rerender. `syncPush`, `setImportWaar` en `setFormVoor` roepen bewust geen `render()` aan.
2. **Hernoem nooit opslagsleutels of rij-id's.** Denk aan `wm_*`-sleutels en `ontbijt_shelley`/`lunch_shelley`: die staan in elke opgeslagen week. Nieuwe opslag krijgt een nieuwe sleutel met een versie, bijvoorbeeld `_v1`.
3. **Lees afgeleide instellingen altijd via hun functie**, nooit rechtstreeks uit `S` of localStorage. Het gaat om `dayCfgAt()`, `eters()`/`etersAt()`, `aanpakAt()`, `rowWho()`, `rcPorties()`/`slotPorties()`, `tagsOf()` en `boodLijst()`.
4. **Welke rijen een dag heeft bepaal je met `rowsFor(day, wo)`, niet met `ROWS`.** Alles wat slots telt gaat daardoorheen: stats, boodschappen, generator. De export is een bekende uitzondering, die leest de rij-id's met de hand.
5. **Alle hoeveelheden lopen via `parseAmt`/`fmtAmt`/`scaleAmt`.** Er zijn geen vaste huishoudgroottes: `basisPorties()` telt `eters()`.
6. **Losse categorieën** (`weekendsnack`, `mealprep`) blijven buiten de kast, de generator en de boodschappenlijst via `losseCat()`. Er is geen apart uitsluitingssysteem.
7. **Kleuren zijn OKLCH-tokens in `:root`.** Hardcode nooit een hex. Uitzondering: html2canvas kent geen `oklch()`, dus de export zet zelf rgb/hex (zie `docs/export.md`).
8. **Design-regels uit `impeccable`:** geen emoji als iconen (gebruik `ic()`), geen eyebrow boven een kop, geen gekleurde `border-left` van meer dan 1px, monospace alleen voor maten en getallen, en elk interactief element heeft hover/focus/active/disabled.
9. **Controleer op telefoonformaat**, zeker bij de rondleiding, overlays en de zwevende knop.

## Recepten toevoegen

Ingebouwde recepten gebruiken de `r()`-factory in de `RECIPES`-array:
```js
r(id, ebook, "Naam", "categorie", "tijd", [i("ingrediënt","hoeveelheid"), ...], ["stap 1", ...], porties, "voor")
```
- `categorie`: `"ontbijt"` | `"lunch"` | `"diner"` | `"tussendoortje"` | `"weekendsnack"` | `"mealprep"`
- `voor`: `"dirk"` | `"shelley"` | `"beiden"`
- `ebook`: 1–7 voor de bestaande ebooks, `0` voor eigen recepten
- `id`: moet uniek zijn in de hele array

## Waar staat wat

| Onderwerp | Bestand |
|---|---|
| State-patroon, datamodel, constanten, dependencies | `docs/architectuur.md` |
| Volgende maaltijd, eters (wie eet mee), weeknotitie | `docs/planner-en-eters.md` |
| Tags, de losse kiezer, snacks en mealpreps | `docs/tags-en-losse-kiezer.md` |
| Wizard "Plan de week", weekaanpak en de generator | `docs/generator-en-weekaanpak.md` |
| Porties en de hoeveelheden-parser | `docs/porties-en-hoeveelheden.md` |
| Schapindeling en de vastgelegde boodschappenlijst | `docs/boodschappenlijst.md` |
| Instagram- en Gemini-import | `docs/import-gemini.md`, `docs/recept-import.md` |
| Export naar afbeelding of PDF | `docs/export.md` |
| Design tokens, thema's, responsive en de rondleiding | `docs/design-en-themes.md` |
| iPhone-widget (Scriptable) | `docs/iphone-widget.md` |

Voeg je nieuwe "lessen" toe, zet ze dan in het juiste docs-bestand. In dit bestand komen alleen regels die bij élke wijziging gelden.
