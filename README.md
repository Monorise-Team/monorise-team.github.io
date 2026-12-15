# monorise-team.github.io

Strona organizacji Monorise-Team na GitHub Pages.

- https://monorise-team.github.io/monorise-assets/: podgląd zasobów Monorise (ikony, znaki, tapety) z repozytorium [MonoriseAssets](https://github.com/Monorise-Team/MonoriseAssets).
- https://monorise-team.github.io/: przekierowanie na https://monorise.studio.

## Jak to działa

GitHub Pages publikuje wynik workflow `pages.yml`: przekierowanie z `site/` oraz podgląd z publicznego repozytorium MonoriseAssets pod `/monorise-assets/` (składa go skrypt `scripts/site.mjs` z MonoriseAssets). MonoriseAssets nie może uruchomić tego workflow, więc co 15 minut sprawdza on, czy `main` MonoriseAssets się zmienił (porównuje z `/monorise-assets/version.json`), i publikuje tylko wtedy. Od razu: uruchom „Pages” ręcznie w zakładce Actions albo `gh workflow run pages.yml -R Monorise-Team/monorise-team.github.io`.

GitHub wyłącza zaplanowane workflow w publicznym repozytorium po 60 dniach bez commitów. Zwykle nie dojdzie do tego, bo codzienna synchronizacja zasad z Monorise-Team/.github dopisuje tu zmiany; jeśli podgląd przestanie się odświeżać, włącz „Pages” w zakładce Actions.

Zmiany jak w każdym repozytorium Monorise: zgłoszenie, gałąź `flow/<typ>/<numer>-<opis>` od `main`, pull request (zasady w `AGENTS.md`).
