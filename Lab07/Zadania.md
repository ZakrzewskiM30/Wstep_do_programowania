# Zadania lab 8

## Zadanie 1

Napisz program w którym będzie zmienna globalna, w funkcji main stwórz zmienną lokalną i przypisz jej watrość zmiennej globlanej, po wypisz na ekran adressy obu zmiennych. Następnie napisz funkcję przyjmującą dwie liczby i wypisującą ich adressy i wywołaj ją na wcześniej utworzonych zmiennych. Przed uruchomieniem programu spróbuj przewidzieć jego działanie (ile różnych adresów zostanie wypisanych).

## Zadanie 2

Napisz program który zadeklaruje tablicę `10` elementową i wczyta jej elementy od użytkownika a następnie wypisze je na ekran. Do elementów tablicy odwołuj się za pomocą wskaźników

## Zadanie 3

Napisz funkcję typu void która przyjmuje adressy dwóch zmiennych i zamienia miejscami wartości znajdujące się pod tymi adresami. W programie głównym stwórz dwie zmienne o różnych wartościach i wypisz je przed i po wywołaniu funkcji.

## Zadanie 4

Napisz funkcję która przyjmuje jako argument wskaźnik na tablicę nieujemnych liczb całkowitych i jej rozmiar, funkcja powinna zwrócić największy element tablicy i zamienić jego wartość w oryginalnej tablicy na 0.

## Zadanie 5

Napisz funkcję która przyjmuje wskaźniki na trzy liczby `a, b, c` posortuje wartości tych liczb rosnąco.

## Zadanie 6

Napisz funkcję która przyjuje wskaźnik na pierwszy i ostatni element tablicy liczb typu `int`. Funkcja powinna na podstawie wskaźników obliczyć rozmiar tablicy `n` i wypełnić ją liczbami od 1 do n.

## Zadanie 7

Zadeklaruj trzy tablice 5-elementowe: typu `char`, `int` i `double`. Dla każdej z nich wypisz adresy wszystkich elementów, korzystając z arytmetyki wskaźników (`p`, `p+1`, `p+2`, ...), oraz różnicę (w bajtach) między adresami sąsiednich elementów. Przed uruchomieniem programu spróbuj przewidzieć, o ile będą się różnić kolejne adresy w każdej z tablic, i porównaj to z wartościami `sizeof` dla tych typów.

## Zadanie 8

Napisz funkcję typu `void`, która przyjmuje wskaźnik na tablicę liczb typu `int` i jej rozmiar, a następnie odwraca kolejność elementów tablicy w miejscu (bez używania tablicy pomocniczej). Użyj dwóch wskaźników: jednego ustawionego na początek, drugiego na koniec tablicy, i przesuwaj je ku sobie. Nie używaj indeksów `[]`. Możesz wykorzystać funkcję z zadania 3.

## Zadanie 9

Napisz funkcję typu `void`, która przyjmuje wskaźnik na tablicę liczb typu `int`, jej rozmiar oraz dwa wskaźniki `int *min` i `int *max`. Funkcja powinna znaleźć najmniejszy i największy element tablicy i przekazać je do programu głównego przez wskaźniki `min` i `max`. W funkcji `main` wypisz otrzymane wartości.

## Zadanie 10

Napisz własną wersję funkcji `strlen`: funkcja przyjmuje wskaźnik typu `char *` na napis i zwraca jego długość. Napis przeglądaj, przesuwając wskaźnik aż do napotkania znaku `'\0'` (bez indeksów `[]`). Następnie napisz funkcję, która przyjmuje napis i znak `c`, i zwraca liczbę wystąpień znaku `c` w napisie. Przetestuj obie funkcje na napisie wczytanym od użytkownika.

## Zadanie 11

Napisz funkcję, która przyjmuje wskaźnik na tablicę liczb typu `int`, jej rozmiar oraz liczbę `x`, i zwraca wskaźnik na pierwsze wystąpienie `x` w tablicy lub `NULL`, jeśli `x` w tablicy nie występuje. W funkcji `main`:
- jeśli funkcja zwróci `NULL`, wypisz odpowiedni komunikat,
- w przeciwnym razie wypisz indeks znalezionego elementu (obliczony jako różnica wskaźników) i za pomocą zwróconego wskaźnika zmień wartość tego elementu na `-1`, a następnie wypisz całą tablicę.

## Zadanie 12

Napisz funkcję typu `void`, która przyjmuje wskaźnik na tablicę liczb typu `int`, jej rozmiar `n` oraz liczbę `k`, i przesuwa cyklicznie elementy tablicy o `k` pozycji w prawo (elementy „wypadające” z końca trafiają na początek). Np. dla tablicy `1 2 3 4 5` i `k = 2` wynikiem jest `4 5 1 2 3`. Funkcja powinna działać poprawnie także dla `k > n`. Do elementów tablicy odwołuj się za pomocą wskaźników.

## Zadanie 13 (dodatkowe)

Napisz funkcję typu `void`, która przyjmuje wskaźnik na tablicę liczb typu `int`, jej rozmiar oraz wskaźnik na wskaźnik `int **wsk`. Funkcja powinna ustawić wskaźnik `*wsk` tak, aby wskazywał na największy element tablicy. W funkcji `main` zadeklaruj zmienną `int *p`, wywołaj funkcję, przekazując `&p`, a następnie za pomocą `p` wypisz największy element i jego indeks oraz zwiększ jego wartość o 10. Wypisz tablicę przed i po zmianie.
