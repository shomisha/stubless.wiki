# `Shomisha\Stubless\References\Reference`

The `Reference` class is an abstract class used as a prototype for all of its subclasses that represent a reference to a variable/class/property of some sort.

In addition to serving as a prototype, the `Reference` class also serves as a factory for the classes that inherit it. 

Check out the `Reference` reference below to learn how you can instantiate its children classes


***


## `public static function variable($name)`
Creates an instance of the `Variable` reference class and assigns it a name.

#### Arguments
- $name (string, required)

#### Return Type
`Shomisha\Stubless\References\Reference`


## `public static function this()`
Creates an instance of the `This` reference class.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\References\This`


## `arrayFetch($array, $key)`
Creates an instance of the `ArrayKeyReference` reference class.

#### Arguments
- $array (`Shomisha\Stubless\Contracts\Arrayable`, required)
- $key (`Shomisha\Stubless\Values\AssignableValue`|mixed, required)

#### Return Type
`Shomisha\Stubless\References\ArrayKeyReference`


## `public static function objectProperty($variable, $property)`
Creates an instance of the `ObjectProperty` reference class.

#### Arguments
- $variable (`Shomisha\Stubless\References\Variable', required)

The variable that contains the object. can be either `Variable` or `This`.

- $name (string, required)

The name of the property that is being referenced.

#### Return Type
`Shomisha\Stubless\References\ObjectProperty`


## `public static function staticProperty($class, $property)`
Creates an instance of the `StaticProperty` reference class.

#### Arguments
- $class (`Shomisha\Stubless\References\ClassReference`|`Shomisha\Stubless\Utilities\Importable`|string, required)

The name of the class to be imported. Additionally, a `Shomisha\Stubless\References\StaticReference` or `\Shomisha\Stubless\References\SelfReference` instance can be passed in.

- $name (string, required)

The name of the property that is being referenced.

#### Return Type
`Shomisha\Stubless\References\StaticProperty`


## `public static function staticReference()`
Creates an instance of the `StaticReference` reference class.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\References\StaticReference`


## `public static function selfReference()`
Creates an instance of the `SelfReference` reference class.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\References\SelfReference`


## `public static function classReference($class)`
Creates an instance of the `ClassReference` reference class.

#### Arguments
- $class (`Shomisha\Stubless\Utilities\Importable`|string, required)

#### Return Type
`Shomisha\Stubless\References\ClassReference`