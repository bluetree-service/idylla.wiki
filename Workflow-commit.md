## Tworzenie Commita

_Commit_, czyli zapisanie do repozytorium zmian dokonanych na plikach, to jedna z podstawowych operacji wykonywanych w GIT. _Commit_ może zawiwrać kompletne zmiany dla wymaganego _issue_ lub tylko fragment.  
Każdy _commit_ musi posiadać następujące elementy:

* Nazwę _issue_ oraz jego numer, co będzie wyglądało następująco postaci: `nazwa (issue #numer)`
* Ogólny opis dokonanych zmian w commicie
* Opcjonalnie może zawierać listę zmienionych, dodanych, zmodyfikowanych plików oraz zmian w nim wykonanych.
	* _scieżka do pliku_ - pełna ścieżka do pliku wewnątrz projektu
	* _lista modyfikacji_ - co w pliku zostało dodane/usunięte/zmodyfikowane
	* _stan pliku_ - dodany/zmodyfikowany/usunięty

Przykład rozszerzonego commita:
```
nazwa commita [1.0.0] (issue #3)

This version introduces multiple enhancements:

przykładowy opis commita

Details of additions/deletions below:
--------------------------------------------------------------

Removed:    /jakas/sciezka/plik.txt
            -- Removed --
                opis (opcjonalnie)

Modified:   /jakas/sciezka/plik.txt
            -- Added --
                dodano w pliku:
            -- Updated --
                zmodyfikowano w pliku:
            -- Removed --
                usunięto z pliku:

Added:      /jakas/sciezka/plik.txt
            -- Added --
                opis (opcjonalnie)
```
[Genertator rozszerzonych commitów](http://adamiak.cz/en-GB/commit/)

### Commit z konsoli
Po wykonaniu polecenia `git commit` w konsoli pojawi się edytor tekstowy z listą zmian. W celu edycji wciśnij klawisz `Insert`. Następnie należy wpisać wiadomość na temat celu commita (co zostało zmienione w systemie) oraz odkomentować ścieżki do plików (Wszystkie linie zaczynające się od znaku `#` są zakomentowane i nie pojawią się w wiadomości commita). Po zakończeniu edycji wciśnij przycisk `Esc`, a następnie wcisnąć po kolei klawisze `:wq` i zatwierdzić `enter`.  

W zależności od konsoli, do modyfikowania i zapisu zmian w treści commita mogą służyć kombinacje klawiszy:
Edycja obrazu, bez konieczności wciskania klawisza 'Insert'
`Ctrl + x` w celu zakończenia edycji, następnie klawisz `T`, a następnie `Enter` w celu zapisania zmian.

### Commit z IDE
W zależności od IDE dokonywanie commita może przybierać różne formy. Generalnie sprowadza się do wybrania odpowiednich plików/katalogów, wybrania z menu commit, wpisania opisu i zatwierdzenia commita.