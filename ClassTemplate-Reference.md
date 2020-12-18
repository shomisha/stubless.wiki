# `Shomisha\Stubless\DeclarativeCode\ClassTemplate`

At the core of the package is the `ClassTemplate` Template which is used for generating classes. All other Templates are, to a certain extent, created merely to support generating classes.

## `public static function name($name)`
This method is used for creating an instance of a `ClassTemplate` and giving it a name. It is used as a named constructor.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\DeclarativeCode\ClassTemplate`


## `setName($name)`
Sets the name the generated class should have.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated class should have.

#### Arguments
None

#### Return Type
string


***


## `hasNamespace()`
Returns `true` if the generated class will belong to a namespace, and `false` otherwise.

#### Arguments
None

#### Return Type
bool


## `setNamespace($namespace)`
Sets a namespace to the class to be generated.

#### Arguments
- $namespace (string, required)

#### Return Type
self


## `getNamespace()`
Returns the namespace the generated class will belong to, or null.

#### Arguments
None

#### Return Type
string|null


***


## `imports($imports)`
This method can be used for setting the imports the generated file containing the class should have. It can also be used for retrieving the imports the class template contains.

#### Arguments
- $imports (`Shomisha\Stubless\DeclarativeCode\UseStatement[]`, optional)

#### Return Type
self|`Shomisha\Stubless\DeclarativeCode\UseStatement[]`


## `addImport($import)`
Adds an import to the array of imports the generated class should contain.

#### Arguments
- $import (`Shomisha\Stubless\DeclarativeCode\UseStatement`, required)

#### Return Type
self


## `removeImport($importName)`
Removes an import from the array of import statements the generated class should contain.

#### Arguments
- $importName (string, required)

#### Return Type
self


## `withImports($imports)`
Overrides all the existing imports on the class to be generated.

#### Arguments
- $imports (`Shomisha\Stubless\DeclarativeCode\UseStatement[]`, required)

#### Return Type
self


## `getImports()`
Returns all the imports the generated class will contain.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\DeclarativeCode\UseStatement[]`


***


## `abstract($abstract)`
This method can be used for making the generated class abstract or not. It can also be used for checking whether the generated class should be abstract, if no argument is provided.

#### Arguments
- $abstract (bool, optional)

#### Return Type
self|bool


## `makeAbstract($abstract)`
Makes the class abstract or not, depending on the given argument.

#### Arguments
- $abstract (bool, required, default: `true`)

#### Return Type
self


## `isAbstract()`
Checks whether the generated class should be abstract or not.

#### Arguments
None

#### Return Type
bool



## `final($final)`
This method can be used for making the generated class final or not. It can also be used for checking whether the generated class should be final, if no argument is given.

#### Arguments
- $final (bool, optional)

#### Return Type
self|bool


## `makeFinal($final)`
Make the class final or not, depending on the given argument.

#### Arguments
- $final (bool, required, default: `true`)

#### Return Type
self


## `isFinal()`
Checks whether the generated class should be final or not.

#### Arguments
None

#### Return Type
bool


***


## `public function extends($extends = null)`
This method can be used for setting the parent to the class, or for retrieving the parent when no argument is provided.

#### Arguments
- $extends (string|`Shomisha\Stubless\Utilities\Importable`, optional)

#### Return type
self|string|null


## `public function setExtends($extends)`
Set a parent that the generated class should extend.

#### Arguments
- $extends (string|\Shomisha\Stubless\Utilities\Importable, required)

#### Return type
self


## `public function getExtends()`
Returns the parent class of the generated class.

#### Arguments
None

#### Return type
string|null


***


## `public function implements($interfaces)`
This method can be used for setting the interfaces the generated class should extend, or retrieving them should no argument be provided.

#### Arguments
- $interfaces (string[]|`Shomisha\Stubless\Utilities\Importable[]`, optional)

#### Return type
self|string[]


## `addInterface($interface)`
Adds an interface to the array of interfaces the generated class should implement.

#### Arguments
- $interface (string|`Shomisha\Stubless\Utilities\Importable`, $required)

#### Return Type
self


## `removeInterface($interfaceName)`
Removes an interface from the array of interfaces the generated class implements. The argument passed in should be the name of the interface.

#### Arguments
- $interfaceName (string, required)

#### Return Type
- self


## `withInterfaces($interfaces)`
Overrides all the set interfaces on the generated class. All the new ones will be implemented, all the old ones will not. Does not remove any of the old imports.

#### Arguments
- $interfaces (string[], required)

#### Return Type
self

## `getInterfaces()`
Returns the array of interfaces that the generated class will implement.

#### Arguments
None

#### Return Type
- string[] 


***


## `uses($traits)`
This method can be used for setting the traits the generated class should use, or retrieving them should no argument be provided.


#### Arguments
- $traits (string[]|`Shomisha\Stubless\Utilities\Importable[]`, optional)

#### Return Type
- self|string[]


## `addTrait($trait)`
Adds a trait to the array of traits the generated template should use.

#### Arguments
- $trait (string|`Shomisha\Stubless\Utilities\Importable`, required)

#### Return Type
self


## `removeTrait($traitName)`
Remove a trait from the array of traits the generated class should use. Expects the trait name as an argument.

#### Arguments
- $traitName (string, required)

#### Return Type
self


## `withTraits($traits)`
Overrides all the traits already given to the class template. Does not remove any existing imports.

#### Arguments
- $traits (string[]|`Shomisha\Stubless\Utilities\Importable[]`, required)

#### Return Type
self


## `getTraits()`
Returns all the traits the generated class is going to use.

#### Arguments
None

#### Return Type
string[]


***


## `constants($constants)`
This method can be used for setting constants that the generated class should contain. It can also be used for retrieving the constants, should no argument be provided.

#### Arguments
- $constants (`Shomisha\Stubless\DeclarativeCode\ClassConstant[]`, optional)

#### Return Type
- self|`Shomisha\Stubless\DeclarativeCode\ClassConstant[]`


## `addConstant($constant)`
Adds a constant to the array of constants the generated class should contain.

#### Arguments
- $constant (`Shomisha\Stubless\DeclarativeCode\ClassConstant`, required)

#### Return Type
self


## `removeConstant($constantName)`
Remove a constant from the array of constants the generated class should contain. This method expects the constant name as an argument.

#### Arguments
- $constantName (string, required)

#### Return Type
self


## `withConstants($constants)`
Overrides all the constants the generated class should contain.

#### Arguments
- $constants (`Shomisha\Stubless\DeclarativeCode\ClassConstant[]`, required)

#### Return Type
self


## `getConstants()`
Return all the constants the generated class will contain.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\DeclarativeCode\ClassConstant[]`


***


## `properties($properties)`
This method can be used for setting properties that the generated class should contain. It can also be used for retrieving the properties, should no argument be provided.

#### Arguments
- $properties (`Shomisha\Stubless\DeclarativeCode\ClassProperty[]`, optional)

#### Return Type
self|`Shomisha\Stubless\DeclarativeCode\ClassProperty[]`


## `addProperty($property)`
Adds a property to the array of properties the generated class should contain.

#### Arguments
- $property (`Shomisha\Stubless\DeclarativeCode\ClassProperty`, required)

#### Return Type
self


## `removeProperty($propertyName)`
Removes a property from the array of properties the generated class should contain. Expects the name of the property as an argument.

#### Arguments
- $propertyName (string, required)

#### Return Type
self


## `withProperties($properties)`
Overrides all the properties the generated class should contain. This does not affect the existing import statements on the class in any way.

#### Arguments
- $properties (`Shomisha\Stubless\DeclarativeCode\ClassProperty[]`, required)

#### Return Type
self


## `getProperties()`
Returns all the properties that the generated class should contain.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\DeclarativeCode\ClassProperty[]`


***


## `methods($methods)`
This method can be used for setting methods that the generated class should contain. It can also be used for retrieving the methods, should no argument be provided.

#### Arguments
- $methods (`Shomisha\Stubless\DeclarativeCode\ClassMethod[]`, optional)


#### Return Type
self|`Shomisha\Stubless\DeclarativeCode\ClassMethod[]`


## `addMethod($method)`
Adds a method to the array of methods the generated class should contain.

#### Arguments
- $method (`Shomisha\Stubless\DeclarativeCode\ClassMethod`, required)

#### Return Type
self


## `removeMethod($methodName)`
Removes a method from the array of methods the generated class should contain. Expects the name of the method as an argument.

#### Arguments
- $methodName (string, required)

#### Return Type
self


## `withMethods($methods)`
Overrides the methods that the generated class should contain. This does not affect the existing import statements on the class template in any way.

#### Arguments
- $methods (`Shomisha\Stubless\DeclarativeCode\ClassMethod[]`, required)

#### Return Type
self


## `getMethods()`
Returns all the methods the generated class should contain.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\DeclarativeCode\ClassMethod[]`