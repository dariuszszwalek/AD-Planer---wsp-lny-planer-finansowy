AD PLANER - AKTUALIZACJA: LISTA ZAKUPOW + KARTA/GOTOWKA

CO NOWEGO
- Wspolna lista zakupow synchronizowana przez Google Sheets.
- Dodawanie produktu, ilosci i kategorii.
- Odhaczanie kupionych produktow i usuwanie pozycji.
- Usuwanie wszystkich kupionych produktow.
- Wybor platnosci karta/gotowka przy dodawaniu wydatku.
- Podsumowania wydatkow karta i gotowka dla wybranego miesiaca.

AKTUALIZACJA BACKENDU
1. Otworz arkusz Google polaczony z AD Planerem.
2. Rozszerzenia -> Apps Script.
3. Zrob kopie obecnego kodu na wszelki wypadek.
4. Zastap zawartosc Code.gs zawartoscia pliku AD-Planer-Code.gs.
5. Zapisz projekt.
6. Wybierz Wdróż -> Zarządzaj wdrożeniami.
7. Otworz edycje (ikona olowka) obecnego wdrozenia aplikacji internetowej.
8. W polu Wersja wybierz Nowa wersja i kliknij Wdróż.
   Edytujac istniejace wdrozenie, zachowasz dotychczasowy adres /exec.
9. Jesli Google poprosi o autoryzacje, zaakceptuj wymagane uprawnienia.

Dane w karcie "Dane" nie sa kasowane. Skrypt dopisze naglowek kolumny
paymentMethod w kolumnie H. Stare wydatki pozostana z metoda "Nie określono"
i nie beda doliczane do sumy karty ani gotowki, poniewaz nie znamy metody
historycznych platnosci. Nowe wydatki beda zapisywane jako card albo cash.

Skrypt utworzy nowa karte arkusza "Zakupy". Lista zakupow jest wspolna dla
wszystkich urzadzen korzystajacych z tego samego adresu API.

AKTUALIZACJA FRONTENDU NA GITHUB
1. Otworz swoje repozytorium GitHub Pages.
2. Wgraj/zastap index.html, manifest.webmanifest, sw.js oraz folder icons.
3. Zachowaj nazwe repozytorium i dotychczasowe ustawienia Pages.
4. Zatwierdz zmiany (Commit changes) i poczekaj na publikacje.
5. Jesli telefon pokazuje stara wersje, zamknij aplikacje i otworz ponownie.
   W razie potrzeby wyczysc cache/dane witryny dla strony AD Planera.

Code.gs jest przeznaczony do wklejenia w edytorze Google Apps Script.
Nie musisz umieszczac go w repozytorium GitHub Pages.

BEZPIECZENSTWO
Publiczna strona oznacza, ze adres API wpisany w kodzie jest widoczny.
Nie przechowuj w kodzie hasel ani kluczy prywatnych.
