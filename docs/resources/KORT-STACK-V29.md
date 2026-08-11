# Kortmotor – Vores Camping v29

V29 bruger denne faste, gratis/open-source kort-stack:

- **Renderer:** MapLibre GL JS 5.24.0
- **Kortstile/vector tiles:** OpenFreeMap
- **Kortdata:** OpenStreetMap
- **Ruter og analyser:** OpenRouteService via `api.heigit.org`
- **Valgfrit satellitlag:** Esri World Imagery

MapLibre 5.24.0 er bevidst fastholdt som den sidste v5-udgave, fordi appens nuværende globale script-integration er stabil med v5. MapLibre v6 er ESM-only og kræver en egentlig modul-migrering.

Standardkortet er OpenFreeMap Liberty. Bright, Positron og Fiord er også tilgængelige. Kortmarkører i v29 er neutrale standard-SVG'er frem for specialdesignede billedikoner.
