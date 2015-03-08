# Jak wygląda praca przy Idylli
Opis ważnych informacji dotyczących prac nad projektem, procedur, oraz działania podczas prac.

* [Przyłączenie do projektu](https://github.com/bluetree-service/idylla/wiki/workflow-join)
* [Budowa projektu](https://github.com/bluetree-service/idylla/wiki/workflow-build)
* [Gałęzie w projekcie](https://github.com/bluetree-service/idylla/wiki/workflow-branches)
* [Przygotowanie commitów](https://github.com/bluetree-service/idylla/wiki/workflow-commit)
* [Procedury](https://github.com/bluetree-service/idylla/wiki/workflow-procedures)
* [Dokumentowanie](https://github.com/bluetree-service/idylla/wiki/workflow-doc)
* [Wersjonowanie](https://github.com/bluetree-service/idylla/wiki/workflow-version)

# Pozostałe informacje

## Kamienie milowe (milestones)

Jest to zestaw pewnych nowych elementów, zmian, poprawek w systemie składających się w całość. Zakończenie wszystkich zadań w _Milestone_ najczęściej będzie powiązane ze zmianą wersji aplikacji, oraz wypchnięciem zmian na gałąź **release** i serwer **pre-prod**. Taki _Mileston_ będzie posiadał w nazwie numer kolejnej wersji.  
Każdy _Milestone_ będzie składał się z wielu różnych zadań (issue).

***

## Zadania (issues)

Co prawda znaczenie słowa _issue_ jest zupełnie inne, to w naszym projekcie będzie ono oznaczać poszczególne zadania do wykonania. Mogą one dotyczyć całyc, kompletnych funkcjoinalności, pewnyczh części danej funkcjonalności, zmian w aplikacji, optymalizacji kodu lub poprawy błędów.  
Każdy _issue_ będzie przypisany do odpowiedniego _milestona_ oraz posiadał zestaw tagów oznaczających charakter zadania.

***

## Tagi
* **bug** - oznacza zadanie dotyczące poprawy błędu
* **build** - oznacza zadanie dotyczące rozwijanie podstawowych funkcji aplikacji
* **change** - oznacza zadanie dotyczące modyfikacji dostępnych funkcjonalności
* **duplicate** - oznacza powielone zadanie lub funkcjonalność w aplikacji
* **enchancement** - oznacza zadanie związane z dodanie mnowej funkcjonalności w aplikacji
* **for review** - zadanie wymaga przejżenie przez innego developera
* **for test** - zadanie wymage przetestowanie przez innego developera
* **help wanted** - developer potrzebuje pomocy przy zadaniu
* **invalid** - 
* **question** - developer wymaga odpowiedzi na zadane pytanie dotyczące zadania
* **refactor** - zadanie dotyczące refaktoryzacji wskazanych elementów w aplikacji
* **wontfix** - zadanie nie zostanie wykonane

***

## Changelog

Opisuje listę zmian w między wersjami projektu, zapisane w osobnej części wiki [Changelog](https://github.com/bluetree-service/idylla/wiki/Changelog).  
W pliku tym znajduje się obok wersji data jej wypuszczenia (dołączenie do gałęzi **master**), oraz opis zmian wraz z numerem odpowiadających im issue.  
Przykład changeloga z biblioteki [class-kernel](https://github.com/chajr/class-kernel/wiki/Change-log):
```
## 0.2.0 - 2014-10-22
### Added
* Implement default PHP interfaces [issue #27](https://github.com/chajr/class-kernel/issues/27)
* method naming changes [issue #25](https://github.com/chajr/class-kernel/issues/25)
  changed methods naming:
  * **getObjectError** to **returnObjectError**
  * **getOriginalData** to **returnOriginalData**
  * **hasDataChanged** to **dataChanged**
  * **hasErrors** to **checkErrors**
  * **clearObjectError** to **removeObjectError**
* data preparation [issue #21](https://github.com/chajr/class-kernel/issues/21)
* Add is magic method [issue #15](https://github.com/chajr/class-kernel/issues/15)
* More details about called objects [issue #14](https://github.com/chajr/class-kernel/issues/14)
* Add is magic method [issue #18](https://github.com/chajr/class-kernel/issues/18)
* compare objects [issue #13](https://github.com/chajr/class-kernel/issues/13)
* Documentation change [issue #20](https://github.com/chajr/class-kernel/issues/20)
* set data with check [issue #11](https://github.com/chajr/class-kernel/issues/11)
```