## Procedury

### Rozpoczęcie pracy
Gdy rozpoczynamy pracę nad projektem, pobieramy listę ostatnich zmian na gałęzi, na której pracujemy, oraz ostatnie zmiany na gałęzi developerskiej
* `git fetch upstream`
* `git pull` lub `git merge upstream/fb-{nazwa gałęzi}`
* `git pull upstream develop` lub `git merge upstream/develop`
* `git push origin {nazwa gałęzi}` - wypchnięcie zmian do lokalnego repozytorium
W przypadku problemów należy wykonać `git stash` przed `pull` a następnie `git stash pop` po wykonaniu `pull`

### Aktualizacja repozytorium (konflikty)
Jeśli podczas łączenia zmian powstały konflikty (po komendzie `git merge`) należy je niezwłocznie rozwiązać, a następnie wykonać następujące polecenia
* `git add {plik w którym wystąpił konflikt}`
* `git commit`
* `git push origin {nazwa brancha}`

### Nowa gałąź z głównego repozytorium
* `git fetch upstream`
* `git checkout -b {nazwa lokalnej gałęzi} upstream/{nazwa gałęzi do pobrania}`
Spowoduje to automatyczne pobranie gałęzi z głównego repozytorium, pobranie zmian i przełączenie się na nową lokalną gałąź

### Tworzenie nowego commita
Kiedy chcemy pchnąć nasze zmiany do repozytorium. Przed tym dobrze jest sciągnąć ostatnie zmiany z gałęzi
* `git add {nazwa pliku}` - **opcjonalnie** jeśli stworzyliśmy nowy plik
* `git commit`
* `git push origin {nazwa gałęzi}`
* na stronie githuba tworzymy pull request do głównego repozytorium
Jeśli nie zaszła potrzeba dokonania zmian w commicie, pull request zostanie dołączony do głównego repozytorium

### Gotowy commit do wysłania
Kiedy zakończymy pracę i chcemy przygotować commita łącznie z wypchnięciem go do repozytorium
* `git commit`
* `git fetch upstream`
* `git merge upstream/{nazwa gałęzi na której pracujemy}`
* `git push origin {nazwa gałęzi}` - jesli były konflikty musimy je rozwiązać

### Po wykonaniu zadania
Kiedy zadanie (issue) zostanie wykonane, należy w pierwszej kolejności wykonać `push` do lokalnego repozytorium na GitHub oraz stworzyć _pull request_ do głównego repozytorium. Po tym oznaczamy zadanie tagiem **to review** i czekamy aż inny developer przejży nasze zmiany. Po tym developer zgłasza zmiany do wykonania, a jeśli nie oznacza zadanie tagiem **to test**. Wtedy inny developer sprawdza czy zmiany działają poprawnie i zgłasza błędy lub informuje że _pull request_ jest gotowy do akceptacji.

### Sprawdzanie kodu (Review)
Zanim kod zostanie zaakceptowany w `pull request` musi przejść przez review dokonane przez innego developera. Oznacza to, że inny developer (nie będący autorem kodu) musi go przejrzeć w poszukiwanie ewentualnych błędów/niezgodności.  
Jeśli takowe wystąpiły, autor kodu musi jej poprawić przed akceptacją kodu.  
Wszelkie informacje dotyczące zmian po review oraz wszelkich pytań i wyjaśnień dotyczących zmian należy umieszczać w komentarzach do commita/pull requesta.

### Rozwiązywanie konfliktów w plikach
[Rozwiązywanie konfliktów](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line)