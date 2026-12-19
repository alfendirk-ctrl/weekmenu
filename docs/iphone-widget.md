# iPhone-widget

`widgetScript(hid)` bouwt een Scriptable-script (menu van vandaag + volgende maaltijd) dat de sync-rij via de Supabase REST-API leest. De sync-code is het enige geheim: het script gaat via `kopieerWidgetScript()` (knop in het sync-venster) naar het klembord en staat **nooit** in de repo. De rijen-lijst in het script spiegelt `ROWS`; wijzig je die, pas dan ook het script aan.

`widgetOpdracht(hid)` / `kopieerWidgetOpdracht()` doet hetzelfde voor een Claude-widget: een kant-en-klare opdracht (met sync-code) op het klembord, om in de Claude-app op de iPhone te plakken. De code gaat dus niet via een cloudsessie of de repo.
