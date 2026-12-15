# monorise-team.github.io

Strona organizacji Monorise-Team na GitHub Pages.

- https://monorise-team.github.io/monorise-assets/: podgląd zasobów Monorise (ikony, znaki, tapety) z repozytorium [MonoriseAssets](https://github.com/Monorise-Team/MonoriseAssets).
- https://monorise-team.github.io/: przekierowanie na https://monorise.studio.

## Jak to działa

GitHub Pages publikuje gałąź `gh-pages`. Katalog `monorise-assets/` w tej gałęzi nadpisuje workflow `assets.yml` z MonoriseAssets po każdej zmianie na `main` (klucz wdrożeniowy z prawem zapisu, sekret `PAGES_DEPLOY_KEY` w MonoriseAssets). Nie zmieniaj go ręcznie. Gałąź `main` ma tylko ten opis i wspólne pliki organizacji.
