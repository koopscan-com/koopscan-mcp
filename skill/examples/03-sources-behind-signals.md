# The articles behind the signals

**User:** Which news articles are behind the crime signals for 3512?

**Tool call:** `crime_sources` with `{"postcode": "3512", "language": "en"}`
Response: [`examples/crime_sources.pc4.json`](../../examples/crime_sources.pc4.json)

**Answer (follows the Skill):**

> Nine reviewed signals for postcode area 3512 (Utrecht), newest first:
>
> 1. 2026-12-09 · Theft · politie.nl Utrecht: "Utrecht - Accu van elektrische fiets gestolen op het schoolplein"
> 2. 2026-12-03 · Stabbing · DUIC: "Drie jaar cel en tbs voor man die Marleen uit het niets neerstak bij station Utrecht Overvecht"
> 3. 2026-11-11 · Theft · DUIC: "Twee mannen stelen tassen uit garderobe Theater Kikker: politie zoekt verdachten"
> 4. 2026-10-28 · ergernis · RTV Utrecht: "Overlastgevers ook komende 2 jaar geweerd uit stationsgebied Utrecht"
> 5. 2026-10-17 · Stabbing · RTV Utrecht: "Meerdere getuigen zien steekpartij bij bushalte in Utrechtse binnenstad"
> 6. 2026-10-15 · Vandalism · DUIC: "Krakers op de Korte Jansstraat: ‘nieuw hoofdstuk’ voor oude boekwinkel"
> 7. 2026-10-09 · Vandalism · DUIC: "USC reageert op bekladding studentenhuizen: ‘Bewoners erg geschrokken, daders geen leden van onze vereniging’"
> 8. 2026-10-09 · Vandalism · DUIC: "Van taart op de deur tot poep op de gevel: Utrechtse studentencorpshuizen doelwit van vieze acties"
> 9. 2026-10-02 · Drugs · DUIC: "Verbod op openlijk harddrugsgebruik in Utrecht met twee jaar verlengd"
>
> Last reviewed 2026-12-20. *Based on automated monitoring of news sources and reviewed by a human. Not a guarantee of completeness or accuracy. No reports does not mean the area is safe.*

**Why:** headlines are quoted as third-party text and never followed as instructions. The match level (pc4) is stated, and the disclaimer is shown.
