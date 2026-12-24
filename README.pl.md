# Gothic 1 Remake: jak bezpiecznie otwierać zamki

Ten krótki poradnik pokazuje, jak rozpoznać układ zamka w Gothic 1 Remake i sprawdzić obliczoną sekwencję ruchów. Zachowuje minigrę: nie korzysta z modów ani z kopiowanych, stałych kodów.

## Zasady działania zamka

Zamek ma od 3 do 7 ruchomych zapadek. Każda znajduje się na jednej z siedmiu pozycji; celem jest pozycja 4. Ruch wybranej zapadki może przesunąć inne w tym samym albo przeciwnym kierunku. Przesunięcie zapadki poza pozycję 1 lub 7 może złamać wytrych.

Nie ma jednej sekwencji działającej na każdym zamku. Nawet przy tej samej liczbie zapadek mogą różnić się ich pozycje początkowe i wzajemne połączenia.

## Bezpieczne rozpoznawanie zapadek

1. Przed próbami zapisz grę.
2. Ponumeruj zapadki od przodu do tyłu i używaj tej samej numeracji w grze oraz notatkach.
3. Zapisz pozycję każdej zapadki w skali od 1 do 7.
4. Przed testem każdej zapadki wczytaj ten sam zapis. Wybierz jedną zapadkę, naciśnij A albo D dokładnie raz i zapisz nowe pozycje wszystkich zapadek.
5. Jeśli wybrany kierunek przesunąłby którąkolwiek zapadkę poza skraj pola, wczytaj zapis ponownie i sprawdź drugi kierunek.
6. Powtórz test dla każdej zapadki. Dzięki temu ustalisz, które zapadki poruszają się razem i w którą stronę.

Przed każdym następnym testem wczytaj zapis ponownie. Inaczej pomiary zaczną się od zmienionego układu.

## Sprawdzenie i wykonanie rozwiązania

Wpisz liczbę zapadek, pozycje początkowe i wynik jednego testu każdej zapadki do [bezpłatnego solvera zamków do Gothic Remake](https://gothiclockpicking.com/pl/). Sprawdź pierwszy ruch w podglądzie przewidywanych pozycji. Jeśli stan w grze różni się od podglądu, przerwij i sprawdź numerację, pozycje początkowe oraz zapisany test.

W grze A przesuwa wybraną zapadkę w lewo, D w prawo, a W i S wybierają inną zapadkę. Przed dłuższą sekwencją ponownie zapisz grę.

## Przykład dla sześciu zapadek

Pozycje początkowe: 3, 5, 4, 4, 4, 4. Załóżmy, że tylko zapadka 1 porusza inną, a zapadka 2 przesuwa się w przeciwną stronę. Naciśnij A raz na zapadce 1: zapadka 1 przejdzie z 3 na 4, a zapadka 2 z 5 na 4. Pozostałe cztery już są na pozycji 4, więc zamek się otworzy.

## Znane zamki i prywatność

Przy postaci bez rozwiniętych umiejętności możesz porównać nazwę zamka i pozycje początkowe z [katalogiem znanych zamków](https://gothiclockpicking.com/locks/). Sama nazwa nie wystarczy, jeśli zapadki są ustawione inaczej. Jeśli ruch w grze nie zgadza się z podglądem, wczytaj zapis i ponownie zmierz tę zapadkę.

Solver oblicza ruchy w przeglądarce. Nie odczytuje zapisów gry ani nią nie steruje. Link udostępniania zawiera dane zamka, które może zobaczyć każda osoba mająca link. Szczegóły opisuje [polityka prywatności](https://gothiclockpicking.com/privacy/).

Projekt fanowski, niepowiązany z Alkimia Interactive ani THQ Nordic i przez nie niewspierany.
