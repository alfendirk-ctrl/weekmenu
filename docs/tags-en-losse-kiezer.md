> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Tags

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

# Wat zal ik eten? — de losse kiezer

Een zwevende knop rechtsonder (`.zweef`), op elk scherm, die `renderVerras()` opent. Hij staat **bewust nergens aan vast**: niet aan de kaart met de volgende maaltijd, niet aan de slotkiezer, en hij schrijft uit zichzelf niets in de week. `S.verras` = `{cat, tags, rc, gehad}`; `gehad` is de laatste 30 getoonde recepten, zodat "nog eens" ook echt iets anders geeft en pas opnieuw begint als de pool op is.

`kiesUitAlles(cat, tags, gehad)` trekt uit **`ALL()`** — alle categorieën, inclusief snacks en mealpreps, zonder persoonsfilter. Daarom gebruikt hij **bewust niet `genScore`**: die beloont ingrediënten die je toch al koopt en straft elke nieuwe regel op de boodschappenlijst. Binnen één categorie scheelt dat weinig, maar over de hele kast wint dan altijd het recept met de kortste lijst — gemeten kwam er veertig keer achter elkaar een tussendoortje uit. De scoring hier is: random, min wat je de laatste vier weken at, min wat deze week al op het menu staat, plus de duimpjes (en −50 bij twee omlaag), daarna willekeurig uit de top 5.

Inplannen is een losse handeling: `verrasInWeek()` zet het recept in het slot van **vandaag** dat bij zijn categorie hoort (`CAT_SLOT`). Een weekendsnack of mealprep hoort bij geen slot, dus dan verschijnt die knop niet maar wel de uitleg waarom.

De knop verbergt zichzelf zodra er een venster open staat (`modalOpen()`, die `S.verras` meetelt) en `.app` heeft onderaan extra ruimte zodat hij de laatste kaart in een lijst niet afdekt.

# Losse categorieën — snacks en mealpreps

`LOSSE_CATS = ["weekendsnack","mealprep"]`, getoetst met `losseCat(c)`. Dit zijn recepten die bij geen enkel maaltijdslot horen: ze krijgen een eigen tab en blijven daardoor **vanzelf** buiten de receptenkast, de slotkiezer, de generator en de boodschappenlijst. Er is geen apart uitsluitingssysteem — twee filters doen het werk: `ALL().filter(rc=>!losseCat(rc.category))` in `renderRecepten` en `if(losseCat(rc.category))return false;` in `genPool`. Een derde categorie toevoegen is die array uitbreiden plus een regel in `LOSSE_PAGINA`.

Beide pagina's zijn dezelfde functie: `renderLossePagina(cat)`, gestuurd door `LOSSE_PAGINA[cat]` (titel, uitleg, placeholders, en de `S`-sleutel waar de zoekterm in staat — `snackSearch` / `prepSearch`). Het zoekveld heet `#zoek-<cat>`.

Bij een import kies je in de preview de **bestemming** ("Waar komt het te staan": Recepten / Snacks / Mealpreps) los van het maaltijdtype. Dat gaat via `setImportWaar`, dat net als `setFormVoor` **niet** door `render()` loopt: een rerender zou de correcties wissen die je net in de naam- en ingrediëntenvelden hebt getypt. Het maaltijdveld wordt daarom verborgen, niet weggehaald — flip je terug naar Recepten, dan staat je keuze er nog. `saveCustomRecipe` springt na het opslaan naar `snacks` of `mealpreps`, anders lijkt het toegevoegde recept verdwenen.
