# `Shomisha\Stubless\ImperativeCode\Block`

The `Block` class is used for generating code blocks that are composed of one or multiple imperative code lines. A single block contains multiple instances of `ImperativeCode`, which all compose the final, generated code block.

The `Block` class itself extends the `Shomisha\Stubless\Abstractions\ImperativeCode` abstraction, and thus instances of the `Block` class can also be used as `ImperativeCode` instances that a parent Block contains.

In addition, the `Block` class is used as a factory for other `ImperativeCode` instances using its static methods.

## `public static function fromArray($code)`
This method creates an instance of the `Block` class using the provided array of `ImperativeCode` instances.

#### Arguments
- $code (`Shomisha\Stubless\Abstractions\ImperativeCode[]`, required)

#### Return Type
`Shomisha\Stubless\ImperativeCode\Block`


## `addCode($code)`
This method adds an instance of `ImperativeCode` to the array of `ImperativeCode` instances the Block consists of.

#### Arguments
- $code (`Shomisha\Stubless\Abstractions\ImperativeCode`, required)

#### Return Type
self


## `addCodes($codes)`
This method appends an array of `ImperativeCode` instances to the existing array of `ImperativeCode` instances that compose the Block.

#### Arguments
- $codes (`Shomisha\Stubless\Abstractions\ImperativeCode[]`, required)

#### Return Type
self


***



## `public static function assign($variable, $value)`
This method returns an instance of the `Shomisha\Stubless\ImperativeCode\AssignBlock` created using the method arguments.
This Block is used for generating code for assigning a value to a variable/property.


#### Arguments
- $variable (`Shomisha\Stubless\Contracts\AssignableContainer`|string, required)

This argument should be the container the value should be assigned to. It can either be an instance of an `AssignableContainer` implementing class, or a string.
If a string is provided, an instance of the `Shomisha\Stubless\References\Variable` with the specified name will be automatically created and used for assigning.

- $value (mixed, required)

Any value that can be normalized to an instance of `Shomisha\Stubless\Values\AssignableValue` can be passed as this argument.
This is practically any PHP value except objects that do not inherit the said class.

#### Return Type
`Shomisha\Stubless\ImperativeCode\AssignBlock`


## `public static function return($returnValue)`
This method is used for creating an instance of the `Shomisha\Stubless\ImperativeCode\ReturnBlock` class using the given argument.
This Block is used for generating the code for returning a value from a function/method.

#### Arguments
- $returnValue (mixed, required)

This argument can be any value that can be normalized to an instance of `Shomisha\Stubless\Values\AssignableValue`.
This is practically any PHP value except objects that do not inherit the said class.

#### Return Type
`Shomisha\Stubless\ImperativeCode\ReturnBlock`


## `public static function instantiate($class, $arguments)`
This method is used for creating an instance of the `Shomisha\Stubless\ImperativeCode\InstantiateBlock` class using the name of the class passed in as the argument.
This Block is used for generating class instantiation code.

#### Arguments
- $class (string|`Shomisha\Stubless\Utilities\Importable`, required)
- $arguments (array, optional)

This argument is an array that can contain any prime values (integers, floats, strings, booleans, arrays) or any instances of `Shomisha\Stubless\Values\AssignableValue`.

#### Return Type
`Shomisha\Stubless\ImperativeCode\InstantiateBlock`


## `public static function invokeMethod($variable, $name, $arguments)`
This method is used for creating an instance of the `Shomisha\Stubless\ImperativeCode\InvokeMethodBlock` using the arguments passed in.
This Block is used for generating a non-static method invocation.

#### Arguments
- $variable (`Shomisha\Stubless\References\Variable`, required)

This argument represents the variable containing the object the method should be invoked upon.
It can be either an instance of the `Shomisha\Stubless\References\Variable` class or an instance of the `Shomisha\Stubless\References\This` class.
- $name (string, required)
- arguments (array, optional)

This argument is an array that can contain any prime values (integers, floats, strings, booleans, arrays) or any instances of `Shomisha\Stubless\Values\AssignableValue`.

#### Return Type
`Shomisha\Stubless\ImperativeCode\InvokeMethodBlock`


## `invokeStaticMethod($class, $name, $arguments)`
This method is used for creating an instance of the `Shomisha\Stubless\ImperativeCode\InvokeStaticMethodBlock` using the arguments passed in. 
This Block is used for generating a static method invocation.

#### Arguments
- $class (`Shomisha\Stubless\References\ClassReference`, required)
- $name (string, required)
- $arguments (array, optional)

This argument is an array that can contain any prime values (integers, floats, strings, booleans, arrays) or any instances of `Shomisha\Stubless\Values\AssignableValue`.

#### Return Type
`Shomisha\Stubless\ImperativeCode\InvokeStaticMethodBlock`


## `invokeFunction($name, $arguments)`
This method is used for creating an instance of the `Shomisha\Stubless\ImperativeCode\InvokeFunctionBlock` using the arguments passed in.
This Block is used for generating code for a function invocation.

#### Arguments
- $name (string, required)
- $arguments (array, optional)

This argument is an array that can contain any prime values (integers, floats, strings, booleans, arrays) or any instances of `Shomisha\Stubless\Values\AssignableValue`.

#### Return Type
`Shomisha\Stubless\ImperativeCode\InvokeFunctionBlock`
