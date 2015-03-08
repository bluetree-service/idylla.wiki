## Gałęzie
[Model gałęzi](http://nvie.com/posts/a-successful-git-branching-model/) używany przy tworzeniu Idylli.  
![branch model](http://nvie.com/img/git-model@2x.png)

### Opis gałęzi w projekcie:
* **master** - na tej gałęzi dostępna jest stabilna, oficjalna wersja projektu
* **release** - wersja gotowa do wypuszczenia na gałąź master, po przetestowaniu działania wszystkich funkcjonalności
* **develop** - wersja rozwojowa projektu, na tej gałęzi operują wszyscy developerzy
* **fix** - krytyczne poprawki które muszą być poprawione dla ostatecznej wersji projektu
* **fb-nazwa** -  podstawowe gałęzie developerskie. Każdy _Feature Branch_ odpowiada konkretnej funkcjonalności. Na takiej gałęzi w zależności od komplikacji zadania może pracować jeden lub więcej developerów

### Praca z gałęziami
Kiedy rozpoczynamy pracę nad nową funkcjonalnością musimy stworzyć nowego _Feature Brancha_ lub ściągnąć istniejącego. Dodatkowo należy ściągnąć aktualne zmiany z brancha **develop**, co również musimy uczynić zanim będziemy chcieli pchnąć zmiany z naszego **fb** do **developa**.

### Łączenie gałęzi
Podstawową gałęzią do pracy jest _Feature Branch_ **fb-...** czyli gałąź na której rozwijamy pewną określoną funkcjonalność. Kiedy funkcjonalność jest już gotowa, jeden z developerów którzy nad nią pracowali łączy ją z gałęzią developerską **develop**. Następnie po zakończeniu pewnego zestawu funkcjonalności (Kamienie Milowe _Milestone_ ) i przetestowaniu wszystkie zmiany z gałęzi **develop** trafaiją na gałąź **release** oraz trafiają na serwer _pre-prod_ w celu ostatecznego przetestowania.  
Po zakończeniu testów wszystkie zmiany trafiają na gałąź **master**, wraz z tagiem wersji, po czym trafiają na serwer produkcyjny.  

Wyjątkiem jest gałąź **fix** na której trwają pracę nad znalezionymi w gałęzi **master** błędami. Poprawki z tej gałęzi trafiają na wszystkie inne.

### Więcej o gałęziach:  
[Git Workflows](https://www.atlassian.com/git/workflows/?utm_source=stackoverflow&utm_medium=banner&utm_campaign=git-microsite&utm_content=gitmicro_en_GitflowFeatureBranchForking_728x90)  
[Learn gir Branch](http://pcottle.github.io/learnGitBranching/)

## Feature branch
Wszelkie funkcjonalności systemu są rozwijane na specjalnie przygotowanych do tego gałęziach zwanych _Feature Branchami_. Każda taka gałąź odpowiada za jedną funkcjonalność i zaczyna się od przedrostka **fb-**.  
Jeśli nad daną funkcjonalnością pracuje więcej niż 1 osoba, należy pamiętać aby codziennie przed pracą, lub w trakcie ściągać do swojego repozytorium aktualną wersję danej gałęzi oraz ewentualne nowe zmiany z gałęzi **develop**.

Jeśli tworzenie funkcjonalności zostało zakończone, należy pobrać wszystkie zmiany z gałęzi **develop** po czym po wypchnięciu do swojego repozytorium na github, stworzyć nowego `pull requesta`. Po zaakceptowaniu zmian, zmiany zostaną dołączone do gałęzi **develop**.

Procedura pracy z feature branchami:

### Tworzenie Feature Brancha
* Przełączamy się na gałąź develop `git checkout develop`
* Pobieramy zmiany z głównego repozytorium `git pull upstream develop`
* Wypychamy zmiany na swoje repozytorium `git push origin develop`
* Tworzymy nowego **fb** w repozytorium `git checkout -b fb-{nazwa}`
* Tworzymy nowego **fb** na swoim koncie github.com

### Praca z Feature Branchem
* Na początku pracy pobieramy zmiany z głównego repozytorium `git fetch upstream`
* Lub od innego użytkownika pracującego nad tą samą gałęzią `git fetch {nazwa remota}`
* Dołączenie zmian `git merge upstream/fb-{nazwa}` lub  `git merge {nazwa remota}/fb-{nazwa}`
* Rozwiązywanie konfliktów _(jeśli jakieś wystąpiły, potem `git commit`)_
* Wypchniecie zmian na swoje repozytorium `pit push origin fb-{nazwa}`
* Praca nad zadaniem

### Zakończenie Feature Brancha
* Po zakończeniu pracy commitujemy zmiany `git commit`
* Pobieramy zmiany z głównego repozytorium `git fetch upstream`
* Lub od innego użytkownika pracującego nad tą samą gałęzią `git fetch {nazwa repozytorium}`
* Dołączenie zmian `git merge upstream/fb-{nazwa}` lub  `git merge {nazwa repozytorium}/fb-{nazwa}`
* Rozwiązywanie konfliktów _(jeśli jakieś wystąpiły, potem `git commit`)_
* Pobranie zmian z głównego repozytorium z gałęzi develop `git merge upstream/develop`
* Rozwiązywanie konfliktów _(jeśli były, potem `git commit`)_
* Wypchnięcie zmian na swoje repozytorium `pit push origin fb-{nazwa}`
* Ze swojego konta tworzymy `pull request` do głównego repozytorium, do gałęzi o tej samej nazwie
* Ewentualne poprawki, jeśli takie pojawiły się na stronie `pull requesta`