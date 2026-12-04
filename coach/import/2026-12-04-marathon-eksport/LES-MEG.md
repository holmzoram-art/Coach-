# Marathon – lokal eksport

Eksportert 4. desember 2026 fra Marathon, planrevisjon 7.

1. Pakk ut ZIP-filen i en mappe på PC-en.
2. Dobbeltklikk Marathon.html for å åpne treningsplanen i nettleseren. Innholdet er innebygd i filen og kan leses uten server. Eventuelle eksterne lenker og nettfonter krever nett.
3. Treningsplan.md gir en lesbar tekstversjon. CSV-filen kan åpnes i Excel.

Innhold:
- Marathon.html: nettsidens originale planvisning med siste lagrede treningsdata innebygd.
- treningsplan.json: hele siste lagrede plandokument, inkludert styrke, mål og kontekst.
- historikk/: tidligere plandokumenter, revisjon 1–6.
- endringshistorikk.json: datoer og begrunnelser for alle sju planrevisjoner.
- kildekode/: alle sporede kildefiler fra prosjektet, uten Git-mappen eller installerte pakker.

For Claude Code: åpne denne mappen og bruk treningsplan.json som gjeldende datagrunnlag. Den lagrede planen ligger separat fra koden. Ikke bruk bare seed-data som siste plan. Offlinefilen er en kopi og oppdateres ikke automatisk.

Den komplette serverappen i kildekode/ bruker Node, Vinext og Cloudflare D1. Kildekodens README beskriver prosjektet, men lokal oppstart og import av databasen må tilpasses. HTML-kopien krever ingen installasjon.

Eksporten inkluderer ikke Strava OAuth-tokener, klienthemmeligheter eller aktive innlogginger. Historiske Strava-aktiviteter er ikke hentet som en separat Strava-eksport; korte kildeoppsummeringer som er lagret i plandokumentet er med. Chat-samtalene er ikke del av nettsidens database.

Nettsiden ble ikke endret eller publisert på nytt ved eksporten.
