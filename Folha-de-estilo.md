[Versão em inglês](Coding-Style-Guide)

### Histórico de versão
Data|Versão|Descrição|Autor
-----|------|---------|-------
20/03/2017|1.0|Criação do documento "Tradução em andamento"| Ebenezer
23/03/2017|1.1|Adição da categoria "Comentários"| Atilla Gallio

---

## O guia

Este guia estende e expande o [PSR-1], o padrão básico de codificação.

A intenção deste guia é reduzir o atrito cognitivo ao digitalizar códigos de diferentes autores. Ele faz isso enumerando um conjunto compartilhado de regras e expectativas sobre como formatar o código PHP.

As regras de estilo aqui são derivadas de pontos comuns entre os vários projetos membros. Quando vários autores colaboram em vários projetos, ajuda a ter um conjunto de diretrizes a serem usadas entre todos esses projetos. Assim, o benefício deste guia não está nas próprias regras, mas na partilha dessas regras.


[RFC 2119]: http://www.ietf.org/rfc/rfc2119.txt
[PSR-0]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md
[PSR-1]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md


1. Visão Geral
-----------

- O código DEVE seguir um "guia de estilo de codificação" [PSR-1].

- Código deve usar 4 espaços para recuo, não tabs.

- NÃO DEVE possuir um limite rígido do comprimento da linha;  Um limite DEVE ser flexível de 120 caracteres; Linhas DEVEM ser mais ou menos de 80 caracteres.

- DEVE haver uma linha em branco após uma declaração 'namespace', e DEVE haver uma linha em branco após o bloco 'use' de declarações;

- Abrir chaves para as classes DEVE ser na próxima linha, e chaves de fechamento DEVE ir na linha próxima após o corpo. 

- Abrir chaves para os métodos DEVE ser na próxima linha, e chaves de fechamento DEVE ir na próxima linha após o corpo.

- A visibilidade DEVE ser declarada em todas as propriedades e métodos; 'Abstract' e 'Final' DEVEM ser declarados antes da visibilidade; 'Static' DEVE ser declarado após a visibilidade. 


- Palavras chaves de estruturas de controle DEVEM ter um espaço após eles; Método e chamadas de função NÃO DEVEM. 

- Abrindo chaves para estruturas de controle DEVEM ir na mesma linha, e chaves de fechamento DEVE ir na próxima linha após o corpo.

- Parênteses de abertura para estruturas de controle NÃO DEVE ter um espaço após eles, e parênteses para fechamento de estruturas de controle NÃO DEVE ter um espaço antes.
-
### 1.1. Exemplo

Este exemplo abrange algumas das regras como uma visão geral e rápida:

~~~php
<?php
namespace Vendor\Package;

use FooInterface;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class Foo extends Bar implements FooInterface
{
    public function sampleMethod($a, $b = null)
    {
        if ($a === $b) {
            bar();
        } elseif ($a > $b) {
            $foo->bar($arg1);
        } else {
            BazClass::bar($arg2, $arg3);
        }
    }

    final public static function bar()
    {
        // method body
    }
}
~~~

2. Geral
----------

### 2.1. Padrão básico de codificação

O código DEVE seguir todas as regras [PSR-1].

### 2.2. Arquivos

TODOS arquivos PHP DEVEM usar o Unix LF (linefeed), fim da linha. 

TODOS arquivos PHP DEVEM terminar com uma única linha em branco. 

A tah '?>' de fechamento DEVE ser omitida em arquivos contendo apenas PHP.

### 2.3. Linhas

NÃO DEVE possuir um limite rígido no comprimento da linha.

O limite flexível no comprimento da linha DEVE ser de 120 caracteres; Verificadores de estilo automatizado DEVEM alertar, mas NÃO como um erro de limite flexível.

As linhas NÃO DEVEM ter mais de 80 caracteres; Linhas com mais que isso DEVEM ser divididas em várias linhas subsequentes de no máximo 80 caracteres cada.

NÃO DEVE haver espaço em branco ao final de linhas não em branco. 

Linhas em branco PODEM ser adicionadas para melhorar a legibilidade e para blocos de código.

NÃO DEVE haver mais de uma declaração por linha. 

### 2.4. Indentação

O código DEVE usar recuo de 4 espaços, e não deve usar tabs para recuo.

> Nota: Utilizar apenas espaços, e não misturar espaços com tabs, ajuda a evitar 
> problemas com diffs, patches, histórico e anotações. O uso de espaços 
> também facilita a inserção de sub-indentação para alinhamento das inter-linhas

### 2.5. Palavras-chave e True/False/Null

Em PHP Palavras-Chave[keywords] DEVEM ser minúsculas. 

As constantes do PHP 'true', 'false', e 'null' DEVEM ser minúsculas

Plavras-Chave [keywords]: http://php.net/manual/en/reserved.keywords.php


3. Declarações de 'namespace' e 'use'
---------------------------------

Quando existir, deve HAVER uma linha em branco após a declaração 'namespace'.

Quando existir, todas as declarações 'use' DEVEM seguir a declaração 'namespace'.

DEVE haver uma palavra-chave 'use' por declaração.

There MUST be one blank line after the `use` block.

Deve haver uma linha em branco após o bloco 'use'.

Por exemplo:

~~~php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...

~~~


4. Classes, Propriedades, e Métodos
-----------------------------------

O termo "Classe" refere-se a TODAS as  classes, interfaces, e traits.

### 4.1. 'Extends' e 'Implements'

As palavras-chave 'extends' e 'implements' devem ser declaradas na mesma linha que o nome da Classe. 

A chave de abertura para a Classe DEVE ir em sua própria linha;
A chave de fechamento para a Classe DEVE ir na linha seguinte após o corpo.

~~~php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements \ArrayAccess, \Countable
{
    // constants, properties, methods
}
~~~

As listas de `implements` PODEM ser divididas em várias linhas, onde cada linha subseqüente é recuada uma vez. Ao fazê-lo, o primeiro item na lista DEVE estar na próxima linha, e deve HAVER apenas uma interface por linha.

~~~php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}
~~~

### 4.2. Propriedades

A visibilidade DEVE ser declarada em todas as propriedades.

A palavra-chave `var` NÃO DEVE ser usada para declarar uma propriedade.

NÃO DEVE haver mais de uma propriedade declarada por declaração.

Uma declaração de propriedade é semelhante à seguinte.

~~~php
<?php
namespace Vendor\Package;

class ClassName
{
    public $foo = null;
}
~~~

### 4.3. Métodos

Visibility MUST be declared on all methods.

Method names SHOULD NOT be prefixed with a single underscore to indicate
protected or private visibility.

Method names MUST NOT be declared with a space after the method name. The
opening brace MUST go on its own line, and the closing brace MUST go on the
next line following the body. There MUST NOT be a space after the opening
parenthesis, and there MUST NOT be a space before the closing parenthesis.

A method declaration looks like the following. Note the placement of
parentheses, commas, spaces, and braces:

~~~php
<?php
namespace Vendor\Package;

class ClassName
{
    public function fooBarBaz($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
~~~

### 4.4. Method Arguments

In the argument list, there MUST NOT be a space before each comma, and there
MUST be one space after each comma.

Method arguments with default values MUST go at the end of the argument
list.

~~~php
<?php
namespace Vendor\Package;

class ClassName
{
    public function foo($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
~~~

Argument lists MAY be split across multiple lines, where each subsequent line
is indented once. When doing so, the first item in the list MUST be on the
next line, and there MUST be only one argument per line.

When the argument list is split across multiple lines, the closing parenthesis
and opening brace MUST be placed together on their own line with one space
between them.

~~~php
<?php
namespace Vendor\Package;

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
~~~

### 4.5. `abstract`, `final`, and `static`

When present, the `abstract` and `final` declarations MUST precede the
visibility declaration.

When present, the `static` declaration MUST come after the visibility
declaration.

~~~php
<?php
namespace Vendor\Package;

abstract class ClassName
{
    protected static $foo;

    abstract protected function zim();

    final public static function bar()
    {
        // method body
    }
}
~~~

### 4.6. Method and Function Calls

When making a method or function call, there MUST NOT be a space between the
method or function name and the opening parenthesis, there MUST NOT be a space
after the opening parenthesis, and there MUST NOT be a space before the
closing parenthesis. In the argument list, there MUST NOT be a space before
each comma, and there MUST be one space after each comma.

~~~php
<?php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
~~~

Argument lists MAY be split across multiple lines, where each subsequent line
is indented once. When doing so, the first item in the list MUST be on the
next line, and there MUST be only one argument per line.

~~~php
<?php
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
~~~

5. Control Structures
---------------------

The general style rules for control structures are as follows:

- There MUST be one space after the control structure keyword
- There MUST NOT be a space after the opening parenthesis
- There MUST NOT be a space before the closing parenthesis
- There MUST be one space between the closing parenthesis and the opening
  brace
- The structure body MUST be indented once
- The closing brace MUST be on the next line after the body

The body of each structure MUST be enclosed by braces. This standardizes how
the structures look, and reduces the likelihood of introducing errors as new
lines get added to the body.


### 5.1. `if`, `elseif`, `else`

An `if` structure looks like the following. Note the placement of parentheses,
spaces, and braces; and that `else` and `elseif` are on the same line as the
closing brace from the earlier body.

~~~php
<?php
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
~~~

The keyword `elseif` SHOULD be used instead of `else if` so that all control
keywords look like single words.


### 5.2. `switch`, `case`

A `switch` structure looks like the following. Note the placement of
parentheses, spaces, and braces. The `case` statement MUST be indented once
from `switch`, and the `break` keyword (or other terminating keyword) MUST be
indented at the same level as the `case` body. There MUST be a comment such as
`// no break` when fall-through is intentional in a non-empty `case` body.

~~~php
<?php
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
        echo 'Default case';
        break;
}
~~~


### 5.3. `while`, `do while`

A `while` statement looks like the following. Note the placement of
parentheses, spaces, and braces.

~~~php
<?php
while ($expr) {
    // structure body
}
~~~

Similarly, a `do while` statement looks like the following. Note the placement
of parentheses, spaces, and braces.

~~~php
<?php
do {
    // structure body;
} while ($expr);
~~~

### 5.4. `for`

A `for` statement looks like the following. Note the placement of parentheses,
spaces, and braces.

~~~php
<?php
for ($i = 0; $i < 10; $i++) {
    // for body
}
~~~

### 5.5. `foreach`

A `foreach` statement looks like the following. Note the placement of
parentheses, spaces, and braces.

~~~php
<?php
foreach ($iterable as $key => $value) {
    // foreach body
}
~~~

### 5.6. `try`, `catch`

A `try catch` block looks like the following. Note the placement of
parentheses, spaces, and braces.

~~~php
<?php
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
~~~

6. Closures
-----------

Closures MUST be declared with a space after the `function` keyword, and a
space before and after the `use` keyword.

The opening brace MUST go on the same line, and the closing brace MUST go on
the next line following the body.

There MUST NOT be a space after the opening parenthesis of the argument list
or variable list, and there MUST NOT be a space before the closing parenthesis
of the argument list or variable list.

In the argument list and variable list, there MUST NOT be a space before each
comma, and there MUST be one space after each comma.

Closure arguments with default values MUST go at the end of the argument
list.

A closure declaration looks like the following. Note the placement of
parentheses, commas, spaces, and braces:

~~~php
<?php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
~~~

Argument lists and variable lists MAY be split across multiple lines, where
each subsequent line is indented once. When doing so, the first item in the
list MUST be on the next line, and there MUST be only one argument or variable
per line.

When the ending list (whether of arguments or variables) is split across
multiple lines, the closing parenthesis and opening brace MUST be placed
together on their own line with one space between them.

The following are examples of closures with and without argument lists and
variable lists split across multiple lines.

~~~php
<?php
$longArgs_noVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) {
    // body
};

$noArgs_longVars = function () use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};

$longArgs_longVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};

$longArgs_shortVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use ($var1) {
    // body
};

$shortArgs_longVars = function ($arg) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
    // body
};
~~~

Note that the formatting rules also apply when the closure is used directly
in a function or method call as an argument.

~~~php
<?php
$foo->bar(
    $arg1,
    function ($arg2) use ($var1) {
        // body
    },
    $arg3
);
~~~

7. Comentários
--------------

Serão utilizados comentários acima de todos os métodos explicando o que o método faz, identificando todos os tipos das variaveis que serão recebidas pelo parametro e por fim mostrando o tipo do retorno. Seguindo o seguinte padrão.

~~~php
/**
 * Register a binding with the container.
 *
 * @param  string|array  $abstract
 * @param  \Closure|string|null  $concrete
 * @param  bool  $shared
 * @return void
 */

public function bind($abstract, $concrete = null, $shared = false)
{
    //
}
~~~

8. Conclusion
--------------

There are many elements of style and practice intentionally omitted by this
guide. These include but are not limited to:

- Declaration of global variables and global constants

- Declaration of functions

- Operators and assignment

- Inter-line alignment

- Comments and documentation blocks

- Class name prefixes and suffixes

- Best practices

Future recommendations MAY revise and extend this guide to address those or
other elements of style and practice.