# iPhone-widget

`widgetScript(hid)` bouwt een Scriptable-script (menu van vandaag + volgende maaltijd) dat de sync-rij via de Supabase REST-API leest. De sync-code is het enige geheim: het script gaat via `kopieerWidgetScript()` (knop in het sync-venster) naar het klembord en staat **nooit** in de repo. De rijen-lijst in het script spiegelt `ROWS`; wijzig je die, pas dan ook het script aan.
