# Zadania lab 6

Na tych zajęciach nie korzystaj z pętli!!! 

## Zadanie 1 

Napisz funkcję rekurencyjną obliczającą n!. 

## Zadanie 2 

Napisz funkcję rekurencyjną implementującą algorytm Euklidesa obliczający NWD. 

## Zadanie 3 

Napisz funkcję rekurencyjną która dla podanej liczby n wypisze wszystkie liczby z całkowite z przedziału [1, 2, … ,n]. 

## Zadanie 4 
Napisz funkcję rekurencyjną obliczający n-ty wyraz ciągu Fibonacciego. 

## Zadanie 5 
Za pomocą funkcji rekurencyjnej napisz program, który dla podanej liczby dziesiętnej wypisze na ekren tę liczbę w postaci binarnej. 

## Zadanie 6 

Napisz funkcję rekurencyjną obliczającą sumę cyfr podanej liczby. 

## Zadanie 7 

Napisz funkcję rekurencyjną która dla posortowanej tablicy liczb naturalnych i zadanej liczby sprawdzi, czy liczba jest elementem tej tablicy: 

a) przeszukaj tablicę od lewej do prawej strony 

b) skorzystaj z przeszukiwania binarnego 

## Zadanie 8 

Napisz funkcję rekurencyjną sprawdzającą czy podane słowo jest palindromem. 

## Zadanie 9 (dodatkowe, nieobowiązkowe, jeśli starczy czasu na zajęciach)

Przepisz wcześniejsze zadania w taki sposób, żeby ostatnim działaniem było zawsze wywołanie rekurencyjne funkcji lub zwrócenie wartości. Dodatkowo jeśli dojdzie do wywołania rekurencyjnego powinno być ono ostatnim działaniem. W tych funkcjach nie definiuj dodatkowych zmiennych (można zdefiniować dodatkowe argumenty funkcji i funkcje pomocnicze).

Przykładowo:

`return 1` - ok

`return n` - ok

`return funkcja(n)` - ok

`return funkcja(n-1)` - ok

`return n+funkcja(n-1)` -nie

`return funkcja(n)+funkcja(k)` - nie
