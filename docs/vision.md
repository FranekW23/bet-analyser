# Wizja projektu

## Problem i użytkownik

Aplikacja jest dla osób które interesują się piłką nożną i analizą meczów oraz lubią łączyć pasję z hobbystycznym obstawianiem meczów.
Dziś, aby ocenić, czy kurs jest wiarygodny muszą spędzić wiele czasu na analizie i samodzielnym przeglądaniu każdej statystyki, aby znaleźć dobre typy.
Zadaniem aplikacji jest ułatwienie i przyspieszenie tego etapu.


## MVP

Użytkownik widzi na ekranie terminarz meczów z Premier League, szanse z modelu, szanse z kursu po usunięciu marży i kurs.
Aplikacja za pomocą modelu Poissona zwraca wyróżniony typ rodzaju 1X2, gdzie typ uważany jest wyróżniony, gdy prawdopodobieństwo x kurs > 1. 
Przykładowo model daje 55%, kurs to 2.00, więc 0,55 x 2 = 1,1 i typ jest wyróżniony. Wyróżnienie nie jest rekomendacją zakładu.
Model uczy się na historycznych wynikach, kursy pochodzą z zewnętrznego źródła.

## Poza MVP

- **inne rynki:** liczba goli, rożne, kartki, faule. Do wdrożenia, gdy model oparty na 1X2 będzie działać poprawnie
- **BetBuilder:** zdarzenia są zależne od siebie, MVP testuję tylko 1X2
- **kupon dnia:** jeden kupon, najlepszy możliwy kupon z danego dnia - najlepsze prawdopodobieństwo modelu względem kursu, do wdrożenia po BetBuilder
- **model ML:** model, który uczyłby się na wszystkich meczach z uwzględnieniem cech takich jak aktualna forma czy skład, do wdrożenia na zaawansowanym etapie
- **inne ligi:** rozbudowanie aplikacji o więcej lig, do wdrożenia po zaimplementowaniu reszty funkcjonalności
- **porównanie kursów kilku polskich bukmacherów:** aplikacja sprawdzi, u którego bukmachera kurs jest najkorzystniejszy.




## Miara sukcesu

## Ryzyka