> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Instagram-import

`igFetchCaption` haalt het bijschrift **niet** meer zelf op. De browser mag Instagram niet aanroepen (CORS) en de publieke CORS-proxy's waar dit op leunde zijn dood — gemeten met `ig-probe`: 403, 429 of 522. In plaats daarvan roept de app de Edge Function `ig-import` aan met `{url, household_id, alleen_bijschrift:true}`, die het bijschrift teruggeeft zonder iets op te slaan. Het extraheren tot een recept blijft in de browser, met de key van de gebruiker.

`plakLink` leest het klembord en importeert in één tik: er staat een knopje voor in de kop van de planner (het plak-icoon, naast thema en wolk) en een knop bovenaan het Instagram-tabblad. Dat is de route die het zonder Opdrachten doet — Instagram → Kopieer link → knop. Safari mag het klembord alleen op een gebruikersgebaar lezen, dus dit hangt aan een knop en niet aan het opstarten. `verwerkGedeeld()` doet hetzelfde vanaf `?ig=<link>` in het adres, voor wie het wél via een Shortcut wil.

De functie haalt het bijschrift rechtstreeks bij Instagram op. Dat werkt alleen met een **iPhone-Safari-User-Agent**; met desktop-Chrome komt er een pagina zonder bijschrift terug. Dat is geen detail maar de hele crux — verander die constante niet zonder `ig-probe` opnieuw te draaien.

Microlink staat ernaast als vangnet, en alle routes lopen parallel: het eerste bruikbare bijschrift wint. Twee dingen bewaken die race. `extractCap` geeft `null` zodra het antwoord JSON blijkt en er geen bruikbare `description` in staat — anders viel die JSON door naar de platte-tekst-tak en werd het hele blok als bijschrift doorgegeven. En een kandidaat telt pas mee vanaf **60 tekens**: een accountnaam of paginatitel haalt die drempel niet, zodat een snelle maar lege spiegeldienst de echte route niet aftroeft.

# Gemini-aanroepen vanuit de browser

De modellenlijst wordt een dag bewaard in `wm_models_v1` (per key, nooit gesynchroniseerd). Die werd bij élke import opgehaald — een volle rondgang naar Google voordat er iets kon gebeuren, terwijl de lijst hooguit een paar keer per jaar verandert. Een `404` op een model gooit de bewaarde lijst weg, zodat een ingetrokken model niet blijft plakken.

`doImport` loopt de modellen langs die de key mag gebruiken. Een model dat niet
op tijd antwoordt of onbereikbaar is laat de rest **niet** vallen: dat wordt
onthouden in `lastErr` en de lus gaat door naar het volgende. Pas na het laatste
model volgt een melding. Wachttijd is 90 s voor tekst en 120 s voor foto's —
mobiel internet plus een groot bijschrift haalde de oude 45 s niet.
