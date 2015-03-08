## Wersjonowanie

Wersje dotyczą przede wszystkim pakietu zmian wypchniętych na gałąź **master**. Jednak model ten będzie używany za każdym razem jeśli zajdzie konieczność tworzenia numeru wersji, tak dla Idylli, modułów czy dodatkowych bibliotek dostępnych poprzez _Composera_.  
Obowiązywać będzie standard 3 cyfrowego numeru wersji dla projektu w postaci `X.Y.Z`. Wartości nie mogą być ujemne a każdy projekt podlegający wersjonowaniu będzie mieć osobne repozytorium na GitHub i Packagist.  
W Idylli będzie używany [Semantyczny model wersji](http://semver.org/)

1. Pierwsza cyfra (`X`) oznacza główną wersję. Wersjonowanie rozpoczyna się od `0` które oznacza moduł w fazie prac. Numer `1` oznacza w pełni gotowy z kompletnym zestawem funkcjonalności. Każde zwiększenie głównej wersji oznacza kompletne przebudowanie projektu, ponowne implementacje wybranych metod lub stworzenie zestawu całkowicie nowych. Moduł w kolejnej wersji nie musi być wcale zgodny z poprzednią jeśli chodzi o funkcjonowanie, API itp.  
Podniesienie wersji głównej ustawia pozostałe cyfry na `0`.  
2. Druga cyfra (`Y`) oznacza dokonanie zmian w głównej wersji. Cyfra ta jest zmieniana przy okazji wprowadzania nowych funkcjonalności, zmian w działąniu pewnych elementów systemu, lub usunięciu zbędnych. Oznacza to również zachowanie zgodności z poprzednimi wersjami, wszystkie stare funkcjonalności muszą zostać zachowane z oznaczeniem `@deprecated` w dokumentacji. Zmiana tej cyfry powoduje ustawienie ostatniej cyfry (`Z`) na `0`.
3. Trzecia cyfra (`Z`) oznacza numer poprawki. Ta cyfra jest zmieniana jedynie, jeśli jakaś funkcjonalność działała błędnie i dokonano jej naprawienia. 

Przykładowe wersje:
```
2.0.0 całkowita nowe wersja
1.1.1 kolejna poprawka do całości lub, dodatkowej funkcjonalności
1.1.0 dodano nową funkcjonalność
1.0.2 kolejna poprawka
1.0.1 wprowadzenie poprawki
1.0.0 wersja ostateczna, działająca
0.2.0 dalsza wersja rozwojowa
0.1.0 wstępna wersja rozwojowa
```