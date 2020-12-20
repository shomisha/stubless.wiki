# `Shomisha\Stubless\Comparisons\Comparison`

The `Comparison` class is an abstract used as a prototype for classes that are used for generating PHP code that contains comparisons of any sorts.

This abstract is inherited by the following classes:

- `Shomisha\Stubless\Comparisons\Equals` (`$a == $b`)
- `Shomisha\Stubless\Comparisons\EqualsStrict` (`$a === $b`)
- `Shomisha\Stubless\Comparisons\NotEquals` (`$a != $b`)
- `Shomisha\Stubless\Comparisons\NotEqualsStrict` (`$a !== $b`)
- `Shomisha\Stubless\Comparisons\GreaterThan` (`$a > $b`)
- `Shomisha\Stubless\Comparisons\GreaterThanEquals` (`$a >= $b`)
- `Shomisha\Stubless\Comparisons\LesserThan` (`$a < $b`)
- `Shomisha\Stubless\Comparisons\LesserThanEquals` (`$a <= $b`)
- `Shomisha\Stubless\Comparisons\AndComparison` (`$a && $b`)
- `Shomisha\Stubless\Comparisons\OrComparison` (`$a || $b`)

All of these classes share the same constructor and methods and only differ in the way they are converted to PHP source code.

In order to create an instance of any of the `Comparison` classes you need to pass in two instances of the `Shomisha\Stubless\Values\AssignableValue`, the first one for the left side of the comparison and the second one for the right side of the comparison. The `Comparison` classes inherit the `AssignableValue` class themselves, so you may even compare two comparisons with each other. This characteristic is very important in using the `AND` and `OR` operators, since those are treated as comparisons too. 
You may create a `Comparison` instance using their direct constructors, however the `Comparison` abstract serves as a factory as well as a prototype and has static methods for creating instances of any of the comparison classes. Check out the reference below to see what those methods are.

As mentioned, in addition to comparing values, you may generate PHP code that contains `AND` (`&&`) and `OR` (`||`) operators. This can be done by calling the `and($second)` or `or($second)` methods on any `Comparison` instance. Check out the reference below for a more detailed specification of these methods.

Check out this example:

```php
use Shomisha\Stubless\Comparisons\Comparison;
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Variable;

$testVar = Variable::name('test');
echo Comparison::equals(
	Block::invokeFunction('is_int', [$testVar]),
	true
)->and(
	Comparison::greaterThanEquals($testVar, 5)->or(Comparison::lesserThanEquals($testVar, 10))
)->print();
```

And the output it produces:

```php
<?php

is_int($test) == true && ($test >= 5 || $test <= 10);
```

Finally, you are able to negate any `Comparison` instance, thus prepending the `!` operator to the generated comparison source code. To achieve this, simply invoke the `negate()` method on the comparison you want to negate.

Here's an example that does the same thing as the previous one, just in a different manner:

```php
use Shomisha\Stubless\Comparisons\Comparison;
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Variable;

$testVar = Variable::name('test');
echo Comparison::equals(
	Block::invokeFunction('is_int', [$testVar]),
	true
)->and(
	Comparison::greaterThanEquals($testVar, 5)->or(Comparison::greaterThanEquals($testVar, 10)->negate())
)->print();
```

And its output, of course:

```php
<?php

is_int($test) == true && ($test >= 5 || !($test >= 10));
```


***



## `and($second)`
This method is used for generating PHP code that logically compares two comparisons/values using the `&&` operator.


#### Arguments
- $second (`Shomisha\Stubless\Values\AssignableValue`)


#### Return Type
`Shomisha\Stubless\Comparisons\AndComparison`


## `or($second)`
This method is used for generating PHP code that logically compares two comparisons/values using the `||` operator.


#### Arguments
- $second (`Shomisha\Stubless\Values\AssignableValue`)


#### Return Type
`Shomisha\Stubless\Comparisons\OrComparison`


## `negate($negate)`
This method is used for negating the comparison it is called upon (`!` operator).


#### Arguments
- $negate (bool, optional, default: `true`)


#### Return Type
self



***


## `public static function equals($first, $second)`
This method is used for generating PHP code that compares the equality of the first and second values using the equality operator (`==`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\Equals`


## `public static function equalsStrict($first, $second)`
This method is used for generating PHP code that compares the equality of the first and second values using the strict equality operator (`===`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\EqualsStrict`


## `public static function notEquals($first, $second)`
This method is used for generating PHP code that compares the non-equality of the first and second values using the negated equality operator (`!=`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\NotEquals`


## `public static function notEqualsStrict($first, $second)`
This method is used for generating PHP code that compares the strict non-equality of the first and second values using the negated strict equality operator (`!==`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\NotEqualsStrict`


## `public static function greaterThan($first, $second)`
This method is used for generating PHP code that checks whether the first value is greater than the second (`>`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\GreaterThan`


## `public static function greaterThanEquals($first, $second)`
This method is used for generating PHP code that checks whether the first value is greater than or equal to the second (`>=`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\GreaterThanEqual`


## `public static function lesserThan($first, $second)`
This method is used for generating PHP code that checks whether the first value is lesser than the second (`<`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\LesserThan`


## `public static function lesserThanEquals($first, $second)`
This method is used for generating PHP code that checks whether the first value is lesser than or equal to the second (`<=`).


#### Arguments
- $first (`Shomisha\Stubless\Values\AssignableValue`, required)
- $second (`Shomisha\Stubless\Values\AssignableValue`, required)

#### Return Type
`Shomisha\Stubless\Comparisons\LesserThanEqual`