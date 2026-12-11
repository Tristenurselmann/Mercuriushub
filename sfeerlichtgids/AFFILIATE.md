# Sfeerlichtgids: affiliate-links beheren

De site toont per lamp alle winkels waar hij te koop is, gesorteerd op prijs.
De gegevens staan in `offers.json`.

## Zo werkt het

- Elke lamp heeft een lijst `offers` met winkels.
- Een winkel verschijnt pas op de site als `url` is ingevuld.
- Zijn er minstens twee winkels met een url, dan toont de pagina een prijsvergelijking
  ("laagste prijs" bovenaan). Anders blijft de gewone knop staan.
- Lighto-lampen (`"exclusive": true`) zijn alleen bij Meerdanlicht te koop en hebben één winkel.

## Een winkel toevoegen

1. Meld de site aan bij het affiliateprogramma van de winkel (bijvoorbeeld via Daisycon,
   TradeTracker, Awin of het bol.com partnerprogramma).
2. Maak na goedkeuring per product een deeplink in het netwerk.
3. Zet de deeplink in `url` en de actuele prijs in `price` (tekst, bv. `49,95`).
4. Push naar `main`; Vercel zet het automatisch live.

Controleer prijzen regelmatig, of koppel later de productfeed van het netwerk.
