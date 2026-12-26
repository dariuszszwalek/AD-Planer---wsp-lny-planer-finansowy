AD PLANER – INSTALOWALNA APLIKACJA PWA (ANDROID)

ZAWARTOŚĆ
- index.html: planer finansowy z zachowanym dotychczasowym API Google Apps Script
- manifest.webmanifest: nazwa, ikona i ustawienia instalacji
- sw.js: buforowanie plików aplikacji (bez buforowania danych API)
- icons/: ikony aplikacji

WAŻNE
Aplikacja PWA wymaga publikacji pod adresem HTTPS. Nie da się jej poprawnie
zainstalować bezpośrednio z lokalnego pliku HTML.

PUBLIKACJA PRZEZ GITHUB PAGES
1. Zaloguj się na github.com i utwórz nowe repozytorium, np. ad-planer.
2. Wgraj CAŁĄ zawartość tego folderu do głównego katalogu repozytorium:
   index.html, manifest.webmanifest, sw.js oraz folder icons.
3. W repozytorium otwórz Settings -> Pages.
4. W sekcji Build and deployment wybierz Deploy from a branch.
5. Wybierz branch main oraz folder /(root), następnie Save.
6. Poczekaj na publikację. GitHub pokaże adres HTTPS strony.
7. Otwórz ten adres na telefonie Android w Chrome.
8. Wybierz „Zainstaluj aplikację” z menu Chrome lub użyj przycisku instalacji,
   jeśli przeglądarka go wyświetli.

POŁĄCZENIE Z DANYMI
W kodzie zachowano adres Web App Google Apps Script przekazany w rozmowie.
Adres jest ustawiany automatycznie przy pierwszym uruchomieniu, a później
można go zmienić w aplikacji przyciskiem „Zmień API”. Dane nadal są pobierane
z i zapisywane do istniejącego arkusza przez dotychczasowe API.

UWAGA O TRYBIE OFFLINE
Pliki aplikacji mogą być otwierane z pamięci podręcznej, ale odczyt i zapis
budżetu wymagają połączenia z internetem i dostępności Google Apps Script.

BEZPIECZEŃSTWO
Adres Web App jest wpisany w kodzie aplikacji i może być widoczny dla osób,
które mają dostęp do opublikowanej strony. Upewnij się, że uprawnienia wdrożenia
Google Apps Script i arkusza są ustawione zgodnie z oczekiwanym dostępem.
