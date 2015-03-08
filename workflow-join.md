## Przyłączenie do projektu

### GitHub
Tutaj musimy jedynie wejść na stronę [Idylli](https://github.com/bluetree-service/idylla) i kliknąć przycisk **Fork** znajdujący się w prawym górnym rogu ekranu. To spowoduje sklonowanie projektu do naszego konta i stworzenie repozytorium użytkownika.

### Lokalne repozytorium
1. Tworzymy katalog projektu i otwieramy go
2. W konsoli wpisujemy polecenie `git init`
3. Dodajemy zewnętrzne repozytorium do projektu
  * `git remote add origin https://github.com/{nazwa naszego konta}/idylla.git` - projekt na którym pracujemy i do niego wysyłamy commity 
  * `git remote add upstream https://github.com/bluetree-service/idylla.git` - projekt, z którego pobieramy aktualne zmiany
4. Pobieramy aktualny stan głównego repozytorium `git fetch upstream`
5. Pobieramy dane z wybranej gałęzi głównego repozytorium `git pull upstream master`, gdzie `master` - nazwa głównego brancha  
W celu pobrania aktualnych plików w wersji developerskiej należy użyć polecenia `git pull upstream develop`
6. Tworzymy nową gałąź do pracy `git checkout -b fb-... upstream/develop`