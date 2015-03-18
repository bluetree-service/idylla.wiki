### Xdebug
Jest to rozszerzenie do PHP dające narzędzie do sprawdzania działania kodu w trakcie jego pracy (debugging), dzięki czemu widzimy co dokładnie dzieje się w trakcie pracy aplikacji oraz jakie powstają błędy. Dodatkowo zmienia prezentację błędów.  

Aby użyć tego narzędzia należy:
1. [Instalacja rozszerzenia Xdebug](http://xdebug.org/docs/install)
2. Musimy edytować plik php.ini i poniżej linii z wartością `zend_extension="/usr/local/php/modules/xdebug.so"`  
 dopisać następujące:  
```
_xdebug.remote_enable=1_
_xdebug.remote_host=localhost_
_xdebug.remote_port=9000_
```
3. Należy ponownie uruchomić serwer
4. Konfigurujemy przechwytywanie kodu _(dla PhpStorm)_ wchodzimy do Tools->DBGp Proxy->Configuration
5. Wpisujemy wartości:  
IDE Key: _PHPSTORM_  
Host: _localhost_  
Port: _9000_
6. Do przeglądarki należy dodać 2 zakładki do obsługi Xdebug, jedna uruchamiająca Xdebug i druga zamykające Xdebug. Lub odpowiednie wtyczki (np. dla Firefox `The easiest Xdebug`)
7. Uruchamianie Xdebug:  
`javascript:(/** @version 0.5.2 */function() {document.cookie='XDEBUG_SESSION='+'PHPSTORM'+';path=/;';})()`
8. Zamykanie Xdebug:  
`javascript:(/** @version 0.5.2 */function() {document.cookie='XDEBUG_SESSION='+''+';expires=Mon, 05 Jul 2000 00:00:00 GMT;path=/;';})()`
9. Uruchamiamy nasłuchiwanie kodu w PhpStorm oraz oznaczamy linię do przechwycenia
10. Klikamy na zakładkę uruchamiającą Xdebug
11. Odświeżamy stronę i w PhpStorm akceptujamy sesję

* [Konfiguracja w PhpStorm](http://confluence.jetbrains.com/display/PhpStorm/Zero-configuration+Web+Application+Debugging+with+Xdebug+and+PhpStorm?_ga=1.25858365.1851785847.1400431917)
* [Konfiguracja w Netbeans](http://wiki.netbeans.org/HowToConfigureXDebug)
* [Konfiguracja w Apatana](http://devcircle.blogspot.com/2013/02/enable-xdebug-in-aptana-studio-3x.html)

### Przydatne polecenia GIT
* **git init** - inicjalizuje repozytorium GIT w katalogu
* **git clone {adres repozytorium}** - klonuje repozytorium do katalogu
* **git status** - pokazuje status repozytorium (pokazuje informację o zmodyfikowanych, nowych, usuniętych oraz nie należące do repozytorium plikach)
* **git remote add {jakaś nazwa} {adres repozytorium}** - dodaje repozytorium innego użytkownika (`git remote add upstream https://github.com/bluetree-service/idylla.git`)
* **git remote -v** lista wszystkich zewnetrznych repozytoriów
* **git remote rm {nazwa dla remota}** - usuwa zewnętrzne repozytorium
* **git fetch {nazwa remota}** - pobiera listę zmian z innego repozytorium (w tym pokazuje nowe gałęzie)
* **git branch** - lista gałęzi w repozytorium
* **git branch -d {nazwa gałęzi}** - usuwa wskazaną gałąź
* **git checkout {nazwa gałęzi}** - przełącza na podaną gałąź
* **git checkout -b {nazwa gałęzi}** - tworzy nową gałąź o podanej nazwie i automatycznie przełącza się na niego
* **git checkout -b {nazwa gałęzi} {nazwa remota}/{nazwa gałęzi}** - tworzy nową gałąź o podanej nazwie, pobiera zmiany ze wskazanego repozytorium i gałęzi i automatycznie przełącza się na niego
* **git checkout {nazwa pliku}** - cofa zmiany na podanym pliku
* **git pull** - pobiera zmiany z aktualnej gałęzi
* **git pull {nazwa gałęzi}** - pobiera zmiany z wybranej gałęzi
* **git pull {nazwa remota} {nazwa gałęzi}** - pobiera zmiany z wybranej gałęzi wybranego zewnętrznego repozytorium
* **git push** - wypycha zmiany na aktualnie wybraną gałąź
* **git push {nazwa gałęzi}** - wypycha zmiany na wskazaną gałąź
* **git push {nazwa remota} {nazwa gałęzi}** - wypycha zmiany na gałąź wskazanego repozytorium
* **git add {ścierzka do pliku}** - dodaje plik do repozytorium (np. `git add folder/plik.php`)
* **git add -A** - dodaje wszystkie nie należące do repozytorium pliki
* **git reset --soft HEAD^** - cofa zmiany bez usuwania dodanych plików
* **git reset --soft {numer commita}** - cofa zmiany bez usuwania dodanych plików do wskazanego commita (`git reset --soft b87dcea`)
* **git reset --hard {numer commita}** - cofa zmiany włącznie z usunięciem plików do wskazanego commita (`git reset --hard b87dced`)
* **git log** - wyświetla listę commitów (od najnowszego)
* **git log -{numer}** wyświetla podaną liczbę ostatnich commitów
* **git log --oneline** - wyświetla commity w postaci skróconej
* **git log -{numer} --oneline** wyświetla podaną liczbę ostatnich commitów w postaci skróconej
* **git log --graph --decorate --oneline** - pokazuje graficzny obraz zmian
* **git log --author={nazwa użytkownika}** - pokazuje commity danego użytkownika
* **git shortlog** - lista commitów użytkowników
* **git shortlog -s -n** - lista użytkowników repozytorium
* **git revert {numer commita}** - tworzy nowego commita z cofnięciem zmian ze wskazanego commita
* **git merge {nazwa gałęzi}** - dołączenie zmian ze wskazanej gałęzi
* **git merge {nazwa remota}/{nazwa gałęzi}** - dołączenie zmian ze wskazanego remota i gałęzi
* **git reset --merge ORIG_HEAD** - resetuje zmiany z ostatniego merg-a
* **git rebase {nazwa gałęzi}** - dołączenie zmian ze wskazanej gałęzi z zachowaniem kolejności wprowadzania zmian
* **git rebase {nazwa remota}/{nazwa gałęzi}** - dołączenie zmian ze wskazanego repozytorium i gałęzi z zachowaniem kolejności wprowadzania zmian
* **git rebase --abort** - przerywa łączenie (możliwe, gdy wystąpią konflikty)
* **git stash** - zapisuje nowe i zmodyfikowane pliki do pamięci podręcznej
* **git stash pop** - przywraca zapisane pliki z pamięci podręcznej
* **git config --global color.ui auto** - włącza koloryzowanie wyników w konsoli
* **git commit** - tworzy commita z aktualnie zmienionych plików
* **git commit -m "wiadomosc"** - tworzy commmita z podaną w cudzysłowach wiadomością
* **git commit --amend -m "{wiadomość}"** - umożliwia zmianę ostatniego commita
* **git diff --name-only {gałąź 1} {gałąź 2}** - porównanie dwóch gałęzi
* **q** - wyjście z widoku (np. w przypadku długiego `git log`)

### Dokumentacja Gita
* [Git manual](https://www.kernel.org/pub/software/scm/git/docs/)  
* [Oficjalna dokumentacja GIT](http://git-scm.com/documentation)  
* [GIT po polsku](http://git-scm.com/book/pl/)  
* [GitHub cheatsheet](https://github.com/github/training-materials/blob/master/downloads/github-git-cheat-sheet.pdf?raw=true)  
* [GitHub help](https://help.github.com/)

### Git na systemie Linux
Uruchamiamy konsolę, a następnie w zlaeżności od dystrybucji wydajemy polecenie instalujące GIT. W dystrybucjach zgodnych z _Debian_ należy wydać polecenie `apt-get install git`, lub `sudo apt-get install git` w przypadku braku praw dostępu.

### Git na systemie Windows
Aby używać GIT-a pod systemem Windows należy ściągnąć i zainstalować [GIT for Windows](http://msysgit.github.io/)  
Podczas instalacji zostawiamy wszystkie opcje wybrane domyslnie.
Po zainstalowaniu w celu uruchomienia konsoli uruchamiamy program `Git Bash`.  
Większość poleceń jest zgodnych z powłoką Bash, jednak w celu przejścia do innego katalogu musimy użyć poleceń DOS-owych. 
[Git na systemie Windows](https://windows.github.com/)

### Polecenia Bash
* **ls -la** - listuje wszystkie dostępne pliki
* **ls -lat** - listuje wszystkie dostępne pliki posortowane według czasu modyfikacji
* **du -sh** - pokazuje zajętość całego katalogu
* **du -sh * ** - pokazuje rozmiar poszczególnych plików i katalogów
* **pwd** - aktualny katalog
* **less {plik} | grep "wyrażenie regularne"** - szuka w wybranym pliku podanej wartości
* **tail -f {nazwa pliku}** - pokazuje zmiany na żywo w podanym pliku
* **chmod 0755 {nazwa pliku/katalogu}** - zmiana praw dostępu
* **ls | wc -l** - liczba plików w aktualnym katalogu

### Composer (windows)
Aby mieć możliwość uruchamiania Composera (oraz innych skryptów php) z poziomu konsoli Bash w Windows, musimy wykonać następujące kroki:  
1. Należy ściągnąć odpowiednią wersję [PHP](http://windows.php.net/download/) (5.5 minimum)
2. Ustawić odpowiednią ścieżkę systemową, w tym celu po kolej wykonujemy kroki:  
  * Klikamy `Właściwości` na ikonie `Mój komputer`
  * Wybieramy `Zaawansowane`
  * Następnie `Zmienne środowiskowe`
  * Do zmiennej `Path` dopisz wartość `;/{sama litera dysku}/{katalog z plikiem php.exe}` np. `(;/d/php)`
3. Ponownie uruchom konsolę GIT Bash

W przypadku błędu z plikiem **msvcr110.dll** należy zainstalować **Visual C++** dostępny po [tym linkiem](http://www.microsoft.com/en-us/download/details.aspx?id=30679)