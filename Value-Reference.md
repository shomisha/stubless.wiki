# `Shomisha\Stubless\Values\Value`

The `Value` class is an abstract used as a prototype for classes that are used for wrapping PHP primary values. The values that can be wrapped are the following:
- strings (`Shomisha\Stubless\Values\StringValue`)
- integers (`Shomisha\Stubless\Values\IntegerValue`)
- floats (`Shomisha\Stubless\Values\FloatValue`)
- arrays (`Shomisha\Stubless\Values\ArrayValue`)
- booleans (`Shomisha\Stubless\Values\BooleanValue`)
- null (`Shomisha\Stubless\Values\NullValue`)

In addition to serving as a prototype, the `Value` class also serves as a factory for the classes that inherit it, and thus exposes factory-like methods for creating `Value` classes.

Furthermore, the `Value` class extends the `AssignableValue` abstract and can be used for assigning to `Shomisha\Stubless\Contracts\AssignableContainer` implementations or used as invocation arguments or return values.

You may wonder why Stubless offers both the `Value` and the `AssignableValue` abstractions, and that is because `Value` is used strictly for PHP prime values, and `AssignableValue` is also used for invocations and references, which can also be assigned to containers.


***


## `public static function string($raw)`
Wraps the given string into the `Shomisha\Stubless\Values\StringValue` class.

#### Arguments
- $raw (string, required)

#### Return Type
`Shomisha\Stubless\Values\StringValue`


## `public static function integer($raw)`
Wraps the given integer into the `Shomisha\Stubless\Values\IntegerValue` class.

#### Arguments
- $raw (integer, required)

#### Return Type
`Shomisha\Stubless\Values\IntegerValue`


## `public static function float($raw)`
Wraps the given float into the `Shomisha\Stubless\Values\FloatValue` class.

#### Arguments
- $raw (float, required)

#### Return Type
`Shomisha\Stubless\Values\FloatValue`


## `public static function array($raw)`
Wraps the given array into the `Shomisha\Stubless\Values\ArrayValue` class.

#### Arguments
- $raw (array, required)

#### Return Type
`Shomisha\Stubless\Values\ArrayValue`


## `public static function boolean($raw)`
Wraps the given boolean into the `Shomisha\Stubless\Values\BooleanValue` class.

#### Arguments
- $raw (boolean, required)

#### Return Type
`Shomisha\Stubless\Values\BooleanValue`


## `public static function null()`
Creates an instance of the `Shomisha\Stubless\Values\NullValue`.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\Values\NullValue`


## `getRaw()`
Returns the raw value from the `Value` wrapper.

#### Arguments
none

#### Return Type
mixed