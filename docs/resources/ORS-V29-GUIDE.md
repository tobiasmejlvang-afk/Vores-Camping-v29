# OpenRouteService – Vores Camping v29

Den vedhæftede OpenRouteService CLEAN-pakke (v26.2, oprettet 2026-08-10) er integreret i v29 under `resources/openrouteservice-v29/` og som `openrouteservice-reference-v29.zip`.

## Integrerede moduler
- Directions: bil, HGV/campingvogn, cykel, elcykel, gang, vandring og kørestol
- Geocoding: search, autocomplete, structured og reverse
- Snap: JSON og GeoJSON
- Matrix: direkte og batch fra ét udgangspunkt
- Isochrones: tid og afstand
- POI: camping, service, indkøb, oplevelser m.m. med batching af category_ids
- Elevation: punkt og linje/højdeprofil
- GPX eksport
- Optimization / VROOM

## Vigtige grænser fra referencepakken
- Maks. 50 rutepunkter
- Maks. 6000 km normal Directions-rute
- Maks. 3 alternative ruter
- Maks. 100 km ved alternative/rundtursruter
- Maks. 25 matrix-lokationer med dynamiske argumenter
- Maks. 5 isochrone-lokationer og 10 intervaller
- Maks. 2 km POI-radius
- Maks. 2000 elevation-vertices
- Maks. 5000 Snap-lokationer

## Bil + campingvogn
ORS har ikke en særskilt campingvognsprofil. V29 bruger `driving-hgv` som konservativ profil, hvor køretøjets mål, vægt og akseltryk kan indgå.

API-nøglen gemmes lokalt under **Indstillinger → Ruteplanlægning** og er ikke inkluderet i GitHub-filerne.
