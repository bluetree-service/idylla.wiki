## Dokumentowanie kodu

Dokumentacja klass i metod powinna być zgodna z formatem phpdoc](http://phpdoc.org/). Każda metoda oraz właściwość obiektu musi posiadać dokumentację, która opisuje do czego służy.  
W przypadku właściwości, dodatkowo jaką wartość może przyjmować _(np. `@var array` lub `@var array|null|string` lub też nazwa klasy, jaka może być trzymana we właściwości)_, a w przypadku metod, jakie posiada parametry wejściowe, zwracane dane oraz ewentualne exceptiony.

### Dokumentacja pliku
```php
/**
 * opis klasy
 *
 * @package     {nazwa pakietu głównego}
 * @subpackage  {nazwa komponentu/modułu}
 * @author      Imię Nazwisko    <adress e-mail>
 *              Opcjonalnie drugi autor itd.
 * @copyright   nazwa właściciela praw autorskich rok
 */
```

### Dokumentacja właściwości
```php
/**
 * opis właściwości
 *
 * @var array
 */
public $variable = [];
```
```php
/**
 * opis właściwości
 *
 * @var Some\Class
 */
public $variable;
```

### Dokumentacja metody
```php
/**
 * opis metody
 *
 * @param int $var1 
 * @param null|string $var2
 * @return string
 */
public function someMethod($var1, $var2 = null)
{
    return $var1 . $var2;
}
```
```php
/**
 * opis metody
 *
 * @param int $var1 
 * @param null|string $var2
 * @throws Exception
 */
public function someMethod($var1, $var2 = null)
{
    throw new Exception(' błąd :(');
}
```
```php
/**
 * opis metody
 *
 * @param Some\Class $var1 
 */
public function someMethod(Some\Class $var1)
{
    
}
```

### Dokumentacje pomocnicze
Jeśli jakaś metoda zwraca wartość w postaci różnych klas (nie możemy zadeklarować klasy w @return), a wiemy jakiego typu zwróci klasę, używamy dokumentacji pomocniczej. Umożliwi to IDE podpowiadanie kodu operując na zmiennej, przydatne przy Dependency Injection oraz przy przetwarzaniu w pętli.
```php
/** @var Some\Class $var */
$var = $this->someMethod('Some\Class');
```
```php
$arrayData = $this->someMethod();
/** @var Some\Class $var */
foreach ($arrayData as $var) {
    $var->method();
}
```

### Dodatkowe dokumentacje
Czasem zajdzie potrzeba dodania dodatkowych dokumentacji, które będą częścią repozytorium. W takim przypadku dokumentacja powinna znajdować się w katalogu `/doc` w głównym katalogu projektu i być zapisana jako plik typu MarkDown `*.md`.  
Jest to standardowy format reprezentacji tekstu przez github i wszystkie dokumenty wiki są zapisane w tym własnie formacie.

Więcej na temat języka `md` i jego możliwości na stronie [Githuba](https://guides.github.com/features/mastering-markdown/)

### ToDo
Czasem zachodzi potrzeba zakończenia prac nad niektórymi metodami i wypchnięciem zmian na niedokończonej funkcjonalności. Może to oznaczać dopisanie kompletnej logiki, refactor, lub rozbudowa o brakujące funkcje.  
Wtedy dopisujemy w dokumentacji `@todo` wraz z opisem zmain jakie należy wprowadzić.

### Depracated
Jeśli metoda staje się zbędna, lub jej logika zostaje przeniesiona do innej metody, a nie dokonujemy kompletnej przebudowy aplikacji (pierwsza cyfra w wersji zostaje bez zmian), musimy oznaczyć metodę jako przestarzałą dopisując w dokumentacji `@deprecated`

### Inne
[Praca przy projektach Open Source](http://code.tutsplus.com/tutorials/effectively-contributing-to-open-source-projects-webmaker--cms-23093
)