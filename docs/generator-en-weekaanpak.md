> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Weekaanpak — de week met tags

De wizard (“Plan de week”) opent op **stap 0**: alle dagen onder elkaar, drie vakjes per dag (ontbijt, lunch, diner) en een bak met tags. Je tikt een tag aan en daarna de vakjes (op een computer kun je ook slepen); een vakje met diezelfde tag nogmaals aantikken wist hem. Wat leeg blijft vult de generator. Een dag aan/uit zet je met een tik op de dagnaam. **De wizard heeft drie stappen: 0 (week & tags) → 2 (“Wil je iets vastzetten?”, de vaste maaltijden, mag je overslaan) → 4 (het voorstel, met “Week inplannen”).** De stapnummers 1, 3 en 5 bestaan niet meer: de tijd-per-dag-stap, de generatoropties en tagfilter (`S.wiz.reuse` en `useRatings` staan nu altijd aan, `S.wiz.tags` is weg) en de “wat heb je al in huis”-controle zijn eruit gehaald omdat het scherm te vol werd. De maximale kooktijd per dag zet je nog wel in de planner (“Max. kooktijd” in de dagweergave); wat je al in huis hebt vink je af op de boodschappenlijst zelf.

- Opslag: `{slots:{"ma_ontbijt":"prep","do_lunch":"kant","za_diner":"t:flatbread"}, prep:{ontbijt:{url,naam}}}`. Vaste stand in `S.cfg.aanpak`, per week te overrulen in `wm_aanpak_YYYY-MM-DD` — hetzelfde patroon als eters. Lees via `aanpakAt(wo)`, nooit rechtstreeks; die is tolerant voor een leeg of ouder formaat. Schrijven gaat per week (`aanpakZet(wo,…)`), want de wizard kan twee weken tonen.
- **Soorten tag.** `prep` is **een link, geen recept uit de kast**: bij de eerste mealprep-tik vraagt een formulier (`#aanpak-url`, `#aanpak-naam`) om een URL en een optionele naam, één keer per maaltijdsoort per week (`aanpakPrep`, `aanpakPrepBewaar`). Die zet de generator als `prepSlot` — een `geen:"prep"`-slot met `link` en zonder ingrediënten — op alle vakjes met die tag, dus ook niets op de boodschappenlijst; de planner en de volgende-maaltijdkaart tonen er een linkknop bij. Een oudere opslag met een recept-id (`prep:{ontbijt:<rcId>}`) wordt nog gelezen. Tik op de kolomkop (Ontbijt/Lunch/Diner) om de gekozen tag op alle geplande dagen te zetten, of hem er weer af te halen als hij er al overal staat (`aanpakKolom`). `kant`/`werk` zijn geen recept maar een slot met `geen:"kant"|"werk"` (`geenSlot`, `isGeen`): zonder ingrediënten, dus vanzelf niet op de boodschappenlijst, wel een gevuld slot in planner en volgende-maaltijdkaart; `pickSlot` opent daar de kiezer, en de slotkiezers bieden ze bij lunch ook los aan. `t:<tag>` laat de generator voor dat vakje uit recepten met die tag kiezen (`heeftTags`, valt terug op de hele pool als er niets is) — ook bij het opnieuw trekken van één slot, en een bestaand recept zonder die tag wordt vervangen.
- **`custom`** (“Custom”) is een eigen invulling met een subtitel, zonder recept: opgeslagen als `"c:<subtitel>"` in `slots`, gemaakt met `customSlot` (`geen:"custom"`, de subtitel is de `name` van het slot, of “Custom” als je niets invult). Tik je met Custom geselecteerd op een vakje of op een kolomkop, dan vraagt een formulier (`#aanpak-sub`, `S.aanpakCustom`) om de subtitel; tik je op een bestaand Custom-vakje, dan wijzig je hem. In het raster staat “Custom” met de subtitel eronder. Ook de slotkiezers (planner en wizard) hebben een “Custom…”-knop op elke rij, via `prompt()`. Geen ingrediënten, dus niets op de boodschappenlijst.
- **`leeg`** (“Leeg laten”) houdt een vakje bewust leeg: `wizGenPreview` zet het op `null`, ook als er eerder iets stond, en `wizRerollSlot` laat het met rust. Wat het voorstel daarna inplant overschrijft de oude inhoud met `null`, dus het slot is echt leeg. De volgende-maaltijdkaart meldt een leeg diner van vandaag of morgen nog steeds als “Nog niets gekozen”.
- **Welke rij**: `aanpakRij` kiest Dirks rij bij apart eten, anders de gedeelde; Shelleys eigen bord blijft aan de generator.
- **De wizard plant standaard voor de week erop** (`wizStart` zet `S.wiz.weeks=[1]`; “Deze week erbij” staat onder het raster). Daarom neemt `recentlyUsed(n, basis)` de te plannen week als vertrekpunt — anders telt de lopende week niet mee als “vorige week” en komt het diner van deze week gewoon terug — en `slotEters(day,rowId,wo)` rekent voor de gekozen week. Na “Week inplannen” springt de weergave naar die week.
- In `wizGenPreview` gaat de aanpak vóór wat er al stond maar na een vastgezet slot (`S.wiz.locks`); `S.wiz.vasteRc` gaat erboven. Vakjes zonder tag veranderen niet tot je “Opnieuw” drukt.
- De bak toont de vaste tags plus `alleTags()` — de tags die je ook in de receptenkast en de generator gebruikt. De geselecteerde tag staat in `S.aanpakTag` en wordt niet bewaard.

# The week generator

`wizGenPreview(force)` scores candidates instead of drawing blindly from a shuffled pile (`genScore` / `genTake` / `genPool`):

- ingredient overlap with what's already planned `+0.9` per shared ingredient (max 3), `−0.15` per new one (max 6) (toggle: `S.wiz.reuse`). Capped on purpose: uncapped, the recipe with the shortest list always won and the same dishes cycled
- recipes eaten in the last 8 weeks (`recentlyUsed`, weighted 1 → 0.15 by age) `−2.6` each; a repeated first word of the name (`naamStam`, "Kip …") within the week `−1.2` — without this the reuse scoring returns the same week every week
- ratings `±2.5` per thumb, `−50` at two thumbs down (toggle: `S.wiz.useRatings`)
- `−100` for anything already used this week, so a week never repeats itself
- noise `0–2.2`; the winner is drawn at random from the top 6, otherwise every week would be identical

Days that are off (`plan:false`) are skipped entirely; `maxTijd` filters the candidate pool by `parseInt(rc.time)` but falls back to the full pool rather than leaving a slot empty.

Slots can be pinned (`S.wiz.locks`, keyed `"<wo>_<day>_<rowId>"`); pinned slots survive regeneration and count as context for the rest of the week. The wizard opens on step 0 (`wizStart()`); the proposal (step 4) is generated when you leave step 2, and from the proposal you can jump back to steps 0 and 2.

Diversity, measured over 12 simulated weeks: 55 unique dinners (was 40), 0 dinners repeated from the previous week (was 7/84). Earlier measure over 8 weeks (before the mealprep slot was dropped): ~93 unique ingredients per week with reuse on vs ~111 off, 36 unique dinners across those weeks, 4/49 dinners repeated from the week before, 0 repeats within a week.

## Stapel — eerst alles één keer

`stapelAlle(skip)` leidt per maaltijdsoort (`STAPEL_CATS`: diner streng, lunch en ontbijt zacht, tussendoortjes doen niet mee) af welke recepten in de huidige ronde al aan de beurt waren. Er is geen eigen lijst: de functie loopt alle `wm_week_*` door (ook toekomstige weken) en telt wat in een slot staat. Zijn alle recepten van een soort geweest, dan begint de ronde opnieuw (`rondes`). Wissen of vervangen in de planner geeft een recept dus vanzelf terug. Recepten met twee duimen omlaag doen niet mee.

- `stapelStraf(rc, stapel, schaal)`: diner −60 (−4 bij een duim omhoog), ontbijt/lunch −2,2 (−0,8). In `genScore` direct na de −100 voor "al deze week". Valt de stapel leeg, dan begint hij vanzelf opnieuw, want dan is niemand meer "gehad".
- De wizard geeft de weken die hij plant als `skip` mee, anders zou je voorstel zichzelf als "gehad" tellen. `wizRerollSlot` slaat de eigen week over.
- De losse kiezer (`kiesUitAlles`) gebruikt dezelfde straf met schaal 0,05: een zachte voorkeur, geen regel.
- Slotkiezer: recepten die nog niet aan de beurt waren staan bovenaan, de rest staat gedimd met "gehad 3 dec", plus het filter "Alleen nog niet gehad" (`S.pickNieuw`).
- Receptenkast: bij het filter Diner/Lunch/Ontbijt staat "Diner: 35 van 56 gehad · ronde 3" en de knop "Stapel opnieuw beginnen" (`stapelReset`, slaat de datum op in `wm_stapel_v1`).

Gemeten met 22 gesimuleerde weken diner: 0 herhalingen binnen de eerste ronde van 56 recepten, alle 56 recepten gebruikt.
