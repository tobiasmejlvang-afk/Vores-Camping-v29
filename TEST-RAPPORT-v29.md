# Test-rapport – Vores Camping v29 FINAL

Dato: 11. august 2026

## Resultat

**Release/static checks: 42/42 bestået**  
**OpenRouteService unit checks: 12/12 bestået**

## Kontrolleret

- JavaScript-syntaks for `app.js`, `maps.js` og `ors.js`.
- Gyldig PWA-manifest og ORS JSON-referencefiler.
- Appversion, cache-versioner og statusversion = v29.
- MapLibre/OpenFreeMap/OpenStreetMap/OpenRouteService-stack.
- HeiGIT/ORS-endpoints og v29 ORS-konfiguration.
- Samsung Galaxy Tab S8 Ultra tablet-media-query.
- Fuld sidefane på Overblik og mini-rail på øvrige sider.
- Standard inline SVG-navigation og fjernelse af ikon-upload/custom runtime-ikoner.
- Nyt app-logo, app-ikon og PWA-ikoner med gyldige billeddimensioner.
- 20 optimerede Ferie Vagten-assets og aktive referencer i appen.
- Standard kort- og rutemarkører.
- Vedhæftet ORS-referencepakke integreret byte-for-byte (53 filer) samt ZIP-integritet.
- Alle statiske asset-referencer eksisterer.
- Ingen stale v28 runtime-referencer.
- CSS brace-balance.
- ORS HGV/campingvogn-endpoint og bevarelse af køretøjsbegrænsninger.
- POI batching og centrale ORS limits.

## Browser-smoke-test i bygge-miljøet

En lokal HTTP-server svarer korrekt med HTTP 200. Automatisk Chromium-navigation i dette sandboxmiljø bliver dog stoppet af browserpolitikken med `net::ERR_BLOCKED_BY_ADMINISTRATOR`. Det er derfor **ikke** registreret som en bestået rigtig browser-/touch-test.

Det anbefales efter GitHub Pages-udgivelse at lave den sidste praktiske kontrol på den rigtige Samsung Galaxy Tab S8 Ultra: navigation, touch, kortzoom, markører, ORS-ruteberegning og Ferie Vagten.

## Konklusion

V29 består alle de automatiserede release- og ORS-kontroller, der kan køres i bygge-miljøet. Den eneste test, som ikke kunne automatiseres her, er den faktiske browser/touch-smoke-test på fysisk tablet eller en browser uden sandboxens blokering.
