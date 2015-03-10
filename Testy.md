# Testowanie Idylli

## PHPUnit
[PHPUnit](https://phpunit.de/) jest narzędziem do testowania działania backendu.  
Automatyczne testowanie aplikacji, przy użyciu PHPUnit jest bardzo istotne z kilkorga przyczyn. Po pierwsze umożliwia sprawdzenie czy metody stworzone w ramach klasy (lub nawet wielu klas) działają poprawnie. Po drugie umożliwia sprawdzenie czy zmiany dokonane w ramach jednego zadania nie zepsuły działania pozostałych elementów aplikacji. A po trzecie, przy dobrym pokryciu kodu testami udowadnia że aplikacja działa poprawnie i stabilnie, co zachęca do jej użytkowania.

### Uruchamianie PHPUnit testów
Aby uruchomić testy należy w konsoli wpisać komendę `./test.sh` co uruchomi specjalny skrypt do uruchamiania testów, lub w tradycyjny `php phpunir.phar`. Zalecany jest ten pierwszy sposób, w drugim niektóre z testów mogą się nie uruchomić ze względu na operacje zawarte w pliku `test.sh`

### Dokumentacja
[Dokumentacja PHPUnit-a](https://phpunit.de/manual/current/en/index.html)

***

## Karma
Narzędzie [Karma](http://karma-runner.github.io/0.12/index.html) służy do testowania działania frontendu.

## Dodatkowe informacje

### TDD
[Test Driven Development](http://pl.wikipedia.org/wiki/Test-driven_development) to w skrócie technika tworzenia kodu która zaczyna tworzenie funkcjonalności od napisania testów przyszłych funkcjonalności, a następnie stworzenie tej funkcjonalności.  
W pierwszej fazie (po stworzeniu testu) testy powinny wykonać się z błędem, ponieważ nie mamy działającej implementacji. W drugiej fazie tworzymy działającą implementację, tak aby testy przechodziły poprawnie.  
Więcej informacji:  
http://agiledata.org/essays/tdd.html

### BDD