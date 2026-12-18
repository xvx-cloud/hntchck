# Kiedy polowanie? - robot

Codziennie przeszukuje strony gmin z pliku `sources.json`, znajduje plany polowan (PDF-y, także skany, oraz wpisy na stronie),
odczytuje je modelem AI i zapisuje wynik do `data/hunts.json`.

## Uruchomienie (jednorazowa konfiguracja)
1. Klucz API: console.anthropic.com -> API keys -> utwórz klucz. W ustawieniach rozliczeń ustaw miesięczny limit wydatków (np. 5 USD).
2. GitHub: nowe repozytorium (publiczne), nazwa np. `kiedy-polowanie`.
3. Wgraj do repozytorium pliki: `robot.py`, `sources.json`, `requirements.txt`, `README.md`, a plik `robot.yml` jako `.github/workflows/robot.yml`
   (Add file -> Create new file, w polu nazwy wpisz `.github/workflows/robot.yml` i wklej zawartość). Folder `data` utworzy robot.
4. Settings -> Secrets and variables -> Actions -> New repository secret: nazwa `ANTHROPIC_API_KEY`, wartość: Twój klucz.
5. Zakładka Actions -> "Robot polowan" -> Run workflow. Po kilku minutach w folderze `data` pojawi się `hunts.json`.
6. Wklej na czacie log z uruchomienia (kliknij uruchomienie -> "run" -> rozwiń krok `python robot.py`). NIGDY nie wklejaj klucza API.

## Koszty
`NEW_DOC_LIMIT` (domyślnie 15) ogranicza liczbę nowych dokumentów odczytywanych w jednym uruchomieniu. Niezmienione pliki nie są czytane ponownie.

## Dodawanie miejscowości
Dopisz wpis do `sources.json`: `id`, `name` i adresy startowe (strona urzędu, BIP, podstrona z kołami łowieckimi).
