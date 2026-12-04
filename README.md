# Travel Manager v1.0.0

Local-first travel guide. No budget tracking or photo uploads. Private trip information stays in IndexedDB on your device; do not commit private backups to this public repository.

## Hosting
In repository Settings > Pages choose Deploy from a branch, main, / (root). Once deployed, open https://ecresap.github.io/Travel-Manager/ in Safari and select Share > Add to Home Screen. The initial visit must be online. Core app files are cached by the service worker. External links require connectivity.

## Research import
Import a UTF-8 JSON file with schemaVersion 1, type "trip", and a trip object. Use ISO dates YYYY-MM-DD, numeric latitude/longitude, unique stable IDs, and source URLs. Use null or omit unverified values. Do not fabricate details. Category values: Attractions, Restaurants, Wine bars, Bars, Museums, Markets, Parks, Shopping, Day trips, Other.

Example structure (illustrative placeholders, not researched travel facts):
```json
{"schemaVersion":1,"type":"trip","trip":{"id":"example-trip","name":"Example trip","start":"2027-05-01","end":"2027-05-10","theme":"#244c48","cities":[{"id":"example-city","name":"Example city","country":"Example country","start":"2027-05-01","end":"2027-05-10","timezone":"UTC","neighborhoods":[{"id":"example-area","name":"Example neighborhood","description":"","station":""}],"places":[{"id":"example-place","name":"Example attraction","category":"Attractions","neighborhood":"Example neighborhood","description":"","lat":null,"lng":null,"address":"","website":"","station":"","hours":"","duration":null,"cost":"","reservation":"","sources":[],"priority":"Interested"}]}]}}
```

Reimport a matching trip by ID or name to merge new cities and places; existing personal fields remain untouched and missing research fields may be filled. Duplicate matching uses ID or normalized name and neighborhood. Export a backup before importing. Backups contain sensitive reservations and personal notes; store privately. Backup restore replaces local data after confirmation.

## Current limitations
Map is an offline schematic with coordinates, not a geographic basemap. Google Maps supplies external directions. No cross-device sync, document attachments, real-time flight/weather feeds, or full destination artwork system yet. SVG icon compatibility on iOS requires device verification. No paid API. Data may be lost if browser storage is cleared; export backups regularly.
