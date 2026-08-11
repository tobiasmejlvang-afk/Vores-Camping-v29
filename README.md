# Vores Camping v29 FINAL

Personlig campingdagbog, feriealbum og ruteværksted bygget til GitHub Pages (`main` → `/docs`).

## V29 i korte træk

- Tablet-first layout optimeret til Samsung Galaxy Tab S8 Ultra i landskab.
- **Overblik** beholder den fulde sidefane; øvrige hovedsider bruger en kompakt mini-rail.
- Mindre app-logo i øverste venstre hjørne.
- Standardiserede SVG-ikoner, knapper og kortmarkører i stedet for tidligere specialtilføjelser.
- Nyt app-logo og app-ikon fra den medfølgende Logo-pakke.
- Nyt Ferie Vagten-design med optimerede WebP-assets og tydeligere status/handlinger.
- Kort: MapLibre GL + OpenFreeMap + OpenStreetMap-data.
- Ruter og geodata: OpenRouteService/HeiGIT med de opdaterede v29-grænser og funktioner.
- PWA-manifest og app-ikoner opdateret til v29.

## Udgivelse

Appen udgives direkte fra mappen `docs/`. Se `GITHUB-GUIDE.md`.

## API-nøgle

OpenRouteService API-nøglen tilføjes inde i appen under **Indstillinger → Ruteplanlægning**. API-nøglen skal ikke hardcodes i filer, der pushes til GitHub.

## Test

Se `TEST-RAPPORT-v29.md` og `TEST-RESULTS-v29.json`.
