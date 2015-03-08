## Przykład klasy
Klasa zgodna z przyjętymi w Idylli konwencjami kodowania.
```php
/**
 * przykład klasy zgodnej z konwencjami w Idylli
 *
 * @package     examples
 * @author      Michał Adamiak    <chajr@bluetree.pl>
 * @copyright   Bluetree 2015
 */

namespace Psr;

use Exception;
use Psr\Abstracts;
use Psr\Some\Classes as Foo;

class PsrExample extends Abstracts\AbstractClass implements
    TestInterface,
    Foo\TestInterface
{
    /**
     * testowa stała
     * 
     * @var string
     */
    const TEST_CONSTANT = 'some test value';

    /**
     * publiczna zmienna
     * 
     * @var string
     */
    public $publicVariable = 'other test value';

    /**
     * chroniona zmienna
     * 
     * @var array
     */
    protected $_protectedVariable = [
        'key1'     => 'value',
        'key2'     => 'value',
        'key2342'  => 'value',
        'key14'    => 'value',
        'key2322'  => 'value',
    ];

    /**
     * prywatna zmienna
     * 
     * @var string|null
     */
    private $_privateVariable = null;

    /**
     * tworzy obiekt i ustawia wartość zmiennej
     * 
     * @param string $a
     */
    public function __construct($a)
    {
        $this->_privateVariable = $a . self::TEST_CONSTANT;
    }

    /**
     * przykład konstrukcji if/else/elseif oraz przekazywania parametrów
     * 
     * @param int $a
     * @param int|null $b
     */
    public function ifElseStatement($a, $b = null)
    {
        $bar = new Foo\Bar;

        if ($a === $b) {
            $bar->test();
        } elseif ($a > $b) {
            $bar->foo($a);
        } else {
            Foo\Bar::bin($b, $a);
        }
    }

    /**
     * przykład długiej listy parametrów
     * 
     * @param Foo\Bar $variableType
     * @param mixed $someNewVariable
     * @param bool $anotherVariable
     */
    public function veryLongListOfParameters(
        Foo\Bar $variableType,
        $someNewVariable,
        $anotherVariable = true
    ) {
        
    }

    /**
     * przykład instrukcji switch
     * 
     * @param $expr
     */
    public function switchStatement($expr)
    {
        switch ($expr) {
            case 0:
                echo 'First case, with a break';
                break;
            case 1:
                echo 'Second case, which falls through';
            // no break
            case 2:
            case 3:
            case 4:
                echo 'Third case, return instead of break';
                return;
            default:
                $this->_test();
                break;
        }
    }

    /**
     * przykład różnych pętli
     */
    public function loopStatements()
    {
        $expr       = true;
        $iterable   = [];
        
        while ($expr) {
            // structure body
        }

        do {
            // structure body;
        } while ($expr);

        for ($i = 0; $i < 10; $i++) {
            // for body
        }

        foreach ($iterable as $key => $value) {
            // foreach body
        }
    }

    /**
     * blok try/catch
     */
    public function exceptionStatement()
    {
        try {
            // try body
        } catch (Exception $e) {
            // catch body
        } catch (OtherExceptionType $e) {
            // catch body
        }
    }

    /**
     * anonimowe funkcje (domknięcia / closures)
     * 
     * @return array
     */
    public function anonymousFunctions()
    {
        $var1 = 'test 1';
        $var2 = "test 2 $var1";

        $closureWithArgs = function ($arg1, $arg2) {
            // body
        };

        $closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
            // body
        };

        $longArgsNoVars = function (
            $longArgument,
            $longerArgument,
            $muchLongerArgument
        ) {
            // body
        };

        $this->_test(
            $var1,
            function ($arg2) use ($var1) {
                // body
            },
            $var2
        );

        return [
            $closureWithArgs,
            $closureWithArgsAndVars,
            $longArgsNoVars,
        ];
    }

    /**
     * przykładowe zapytanie SQL
     * 
     * @return string
     */
    public function sqlQuery()
    {
        return "SELECT 'table_id', 'name', 'other_value'
            FROM 'table'
            WHERE 'name' = 'Foo' OR name = 'Bar'";
    }
}

```