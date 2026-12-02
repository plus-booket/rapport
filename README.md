# Månedsrapport

Klinikkens månedsrapport fra Plus Booket med spørgsmål om samarbejdet: `plus-booket.github.io/rapport/?r=<rapport>&k=<nøgle>`.

Siden er en tom skal. Tal og kundenavne hentes fra Plus Bookets backend (Apps Script "Plus Booket Godkendelse") med nøglen i linket, så intet om klinikker eller kunder ligger i dette repo. Linket udløber, og en rapport kan lukkes.

Samme `index.html` bygger også PDF'en: byggescriptet lægger data ind som `window.RAPPORT_PDF` og printer siden. PDF'en er kun til internt brug. Klinikken kan ikke hente den fra siden.

Skrifter: Cormorant Garamond og Jost (SIL Open Font License).

Afregningen vises kun, når data har feltet `afregning`. Byggescriptet regner den ud fra klientlisten (sats, Live-dato, opstartsbeløb) efter "Afregning af resultatgebyr". Klinikken ser den først, når `afregning.til_klient` er true (byggescriptet med `--afregning-til-klient`). Indtil da står den kun i preview'et, og backend'en sender den ikke til klinikkens link. Opfølgningen sendes som klinikkens link med `#afregning`.
