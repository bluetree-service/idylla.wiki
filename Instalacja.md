## Instalacja

### Wersja użytkowa
* Ściągamy aktualną wersję z gałęzi **master**, jeśli posiadamy zainstalowanego GIT-a `git clone https://github.com/bluetree-service/idylla.git`  
lub 
* Ściągamy spakowane pliki ze strony projektu
* Opcjonalnie dodajemy interesujące nas moduły i biblioteki w pliku composer.json
* W konsoli wchodzimy do katalogu Idylli i wpisujemy komendę `php composer.phar install`

### Wersja developerska
* `git remote add upstream https://github.com/bluetree-service/idylla.git`
* `git remote add origin https://github.com/{nazwa konta}/idylla.git` (jeśli jes zforkowany)
* git pull upstream develop
* Opcjonalnie dodajemy interesujące nas moduły i biblioteki w pliku composer.json
* W konsoli wchodzimy do katalogu Idylli i wpisujemy komendę `php composer.phar install`