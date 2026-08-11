# Changelog – Vores Camping v29 FINAL

Dato: 11. august 2026

## Layout og Samsung Galaxy Tab S8 Ultra

- Ny v29 tablet-profil målrettet Galaxy Tab S8 Ultra i landskab.
- Overblik bruger fortsat den fulde sidefane.
- Alle øvrige hovedsider skifter automatisk til en ca. 60 px kompakt side-rail på tablet.
- Logoet i den fulde sidefane er gjort mindre, så indholdet får mere plads.
- Navigation, topbar, dashboard, kortværksted og Ferie Vagten er strammet op med mere konsekvent spacing og færre tunge effekter.

## Ikoner, knapper og branding

- Tidligere brugerdefinerede billedikoner og knapgrafikker fra v28 er fjernet fra runtime.
- Navigation og hurtige handlinger bruger nu ensartede standard line-SVG-ikoner.
- Kort- og rutemarkører bruger nye, enkle standard-SVG'er.
- App-logo og app-ikon er erstattet med de nye filer fra `Logo.zip`.
- PWA-ikoner er regenereret i 192×192 og 512×512.

## Ferie Vagten

- Ferie Vagten er genopbygget visuelt med materialet fra `Ferie Vagten(3).zip`.
- 20 relevante figurer/scener er optimeret til WebP for høj billedkvalitet med væsentligt lavere filstørrelse.
- Kommando/status, patrulje, kontrol, ferie, hvile, radio, skilt, skål m.m. har fået faste roller i brugerfladen.

## Kort og OpenRouteService

- Kortlaget er fastholdt på MapLibre GL + OpenFreeMap + OpenStreetMap.
- OpenRouteService-integrationen er opdateret til appversion 29.0.
- Den vedhæftede CLEAN v26.2-referencepakke er integreret i `docs/resources/openrouteservice-v29/` og som ZIP-reference.
- Opdaterede grænser omfatter bl.a. 50 waypoints, 6000 km directions, 3 alternative ruter og 3500 matrix-kombinationer.
- Campingvogn/HGV-ruter bruger `driving-hgv` og kan bevare dimensioner/vægtbegrænsninger.
- Geocoding, directions, snap, isochrones, matrix, POI, elevation, optimization og Europe road-trip-funktioner er bevaret.

## Oprydning og stabilitet

- Gamle `design-v28` og `ferie-vagt-v28` runtime-assets er fjernet.
- Gamle v28 map/rute-markører er fjernet.
- Cache-busters, manifest og statusside er sat til v29.
- Nye installations-/referenceguides er lagt i `docs/resources/`.
