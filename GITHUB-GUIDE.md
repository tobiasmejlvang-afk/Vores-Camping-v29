# GitHub-guide – Vores Camping v29

V29 er bygget til direkte GitHub Pages-udgivelse fra `main`-branchens `/docs`-mappe. Der kræves ikke en GitHub Action.

1. Åbn det GitHub-repository, hvor Vores Camping ligger.
2. Erstat den eksisterende `docs/`-mappe med `docs/` fra **Vores-Camping-v29-FINAL**.
3. Kontrollér, at `docs/.nojekyll` følger med. Filen kan være skjult i Windows Stifinder.
4. Commit/push ændringerne direkte til `main`.
5. Gå til **Settings → Pages**.
6. Vælg **Deploy from a branch**.
7. Vælg branch **main** og mappe **/docs**.
8. Når GitHub Pages har udgivet ændringen, åbn først `status.html` og kontrollér, at den viser version 29.0.
9. Åbn derefter appens hovedside og lav en kort praktisk test af Overblik, Kort, Ruteplanlægning, Ferie Vagten og Indstillinger.

## OpenRouteService

API-nøglen indsættes i appen under **Indstillinger → Ruteplanlægning**. Læg ikke API-nøglen direkte i GitHub-filerne.

## Hurtig udgivelse

Hvis du bruger den separate `Vores-Camping-v29-docs.zip`, kan dens `docs/`-mappe kopieres direkte ind i repositoryet.
