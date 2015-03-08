## Rozwijanie projektu

### PSR
W projekcie podstawową formą stylu kodowania jest PSR. Jest to ogólnie przyjęty przez społeczność PHP standard tworzenia kodu (formatowanie jak i pewne idee kodowania) w języku PHP.

Podstawą projektu są następujące standardy:

* [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md)
* [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
* [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)

Więcej o standardach [PSR](http://www.php-fig.org/) oraz na [Github.com](https://github.com/php-fig/fig-standards/tree/master/accepted)
[Przykładowa klasa](https://github.com/bluetree-service/idylla/wiki/PSR-class)

### Ustawianie automatycznego sprawdzania kodu
Integralną częścią projektu (repozytorium) jest biblioteka oraz zestaw skryptów mających na celu automatyczne sprawdzanie zgodności kodu ze standardem PSR. Jednak aby uruchomić automatyczne sprawdzanie zgodności kodu przy próbie wykonania `commita` należy dokonać pewnych zmian w plikach kontrolnych repozytorium na dysku. W tym celu:  
* Tworzymy plik `.git/hooks/pre-commit` w katalogu projektu
* W treści wpisujemy:
```
#!/bin/bash
CONFIG_FILE=./shell/phpcs_config ./shell/git/hooks/run_phpcs.sh && ./shell/git/hooks/abort_if_debug_present.sh
```

Od tej pory przy każdej próbie commitowania kodu, zostanie odpalony skrypt który sprawdzi zgodność naszego kodu ze standardem PSR oraz wyświetli informacje o  błędach.

### Dodatkowe opisy zasady formatowania kodu

Prefix metod:  
Zgodnie ze standardem _PSR-2_ metody nie powinny ("Method names SHOULD NOT be prefixed with a single underscore") zawierać podkreślenia przed swoją nazwą. Ponieważ nie jest to wymóg, a jedynie sugestia, ze względu na czytelność kodu wszystkie metody oraz właściwości prywatne i chronione obiektu mają zaczynać się od znaku `_`.
```php
public    $variable;
protected $_variable;
private   $_nextVariable

public function     func(){}
protected function _newFunc(){}
private function   _nextFunc(){}
```

Nazewnictwo:  
Nazewnictwo wszystkich zmiennych, metod, tabel, kolumn itp. powinny być w języku angielskim.  
To samo tyczy się dokumentacji będącą częścią repozytorium (w plikach *.php i *.md)

Operatory porównania:  
Powinno używać się operatora `===` zamiast `==`.  
Zapewnia to sprawdzenie nie tylko wartości, ale i typu zmiennej oraz chroni przed problemami związanymi z automatyczną konwersją typów w PHP.

Zmienne tekstowe:  
Tekst przekazywany do zmiennej, jeśli nie posiada w sobie żadnych zmiennych, powinien być zapisany przy użyciu znaku `'` zamiast `"`. Zapewni to szybsze przetwarzanie tekstu.
```php
$var = 'Teskst';
```

Zmienne tekstowe 2:  
Jeśli w tekście, który ma zostać przypisany do zmiennej znajduje się zmienne powinno używać się poniższych formatów:
```php
$var1 = "Hello $name, welcome back!";
$var2 = "Hello {$name}, welcome back!";
```
zamiast:
```php
$var3 = "Hello ${name}, welcome back!";
```

SQL:  
W zapytaniach SQL wszystkie słowa kluczowe powinny być napisane z dużej litery. Jeśli w zapytaniu występują zmienne lub należy użyć znaku`'`, całość zapytania powinna być zapisana przy użyciu znak `"`.  
Jeśli zapytanie jest zbyt długie na jedną linię (80 znaków, max 120), należy zapytanie podzielić na wiele linii.
```php
$sql = "SELECT 'id', 'name', 'address'
FROM 'users'
WHERE 'name' = 'Foo' OR name = 'Bar'";
```

Kompletne wyrażenia SQL będą używane jedynie w szczególnych przypadkach, generalnie do budowy SQL będą służyły odpowiednie metody.

Łączenie stringów:  
Dane typu string łączone operatorem `.` powinny zawierać spację przed i po operatorze łączenia.
```php
$var = 'string 1' . 'string 2';
```

Tablice asocjacyjne:  
W przypadku jeśli tablica asocjacyjna zawiera więcej niż jedną parę `klucz => wartość`, wszystkie pary powinny znajdować się w nowej linii, a ostatnia kończyć się przecinkiem. Dodatkowo należy zachować odpowiednie formatowanie tak, aby wszystkie wartości znajdowały się w jednej linii.
```php
$someArray = [
    'key1'     => 'value',
    'key2'     => 'value',
    'key2342'  => 'value',
    'key14'    => 'value',
    'key2322'  => 'value',
];
```