# `Shomisha\Stubless\DeclarativeCode\ClassProperty`

The `ClassProperty` template is used for representing properties of a class.

## `public static function name($name)`
This method is used for creating an instance of the `ClassProperty` Template and giving it a name. It is used as a named constructor.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\DeclarativeCode\ClassProperty`


## `setName($name)`
Sets the name the generated property should have.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated class property should have.

#### Arguments
None

#### Return Type
string


***


## `static($isStatic)`
This method can be used for making the class property to be generated static or not. It can also be used for checking whether the property is static, provided no argument is passed to it.

#### Arguments
- $isStatic (bool, optional)

#### Return Type
self|bool


## `makeStatic($isStatic)`
This method can make the property static or not, depending on the argument passed in.

#### Arguments
- $isStatic (bool, required, default: `true`)

#### Return Type
- self


## `isStatic()`
This method returns `true` if the property is static, `false` if it is not.

#### Arguments
None

#### Return Type
bool


***


## `makePublic()`
Makes the class property to be generated have a `public` access modifier.

#### Arguments
None

#### Return Type
self


## `isPublic()`
Returns true if the class property to be generated is `public`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `makeProtected()`
Makes the class property to be generated have a `protected` access modifier.

#### Arguments
None

#### Return Type
self


## `isProtected()`
Returns true if the class property to be generated is `protected`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `makePrivate()`
Makes the class property to be generated have a `private` access modifier.

#### Arguments
None

#### Return Type
self


## `isPrivate()`
Returns true if the class property to be generated is `private`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `setAccess($access)`
Sets the access modifier on the class property go be generated.

#### Arguments
- $access (`Shomisha\Stubless\Enums\ClassAccess`, required)

#### Return Type
self


## `getAccess()`
Returns the access modifier set on the class property to be generated.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\Enums\ClassAccess`


***


## `type($type)`
This method can be used for setting a type to the class property to be generated. It can also be used for retrieving the property type, if no argument is passed.

#### Arguments
- type (string|`Shomisha\Stubless\Utilities\Importable`, optional)

#### Return Type
self|string


## `setType($type)`
Set the type of the class property to be generated.

#### Arguments
- $type (string|`Shomisha\Stubless\Utilities\Importable`, required)

#### Return Type
self


## `getType()`
Return the type of the class property to be generated.

#### Arguments
None

#### Return Type
string|null


***


## `value($value)`
This method can be used for setting value to the property to be generated. It can also be used for retrieving the value of the property to be generated, if no argument is provided.

#### Arguments
- $value (mixed, optional)

#### Return Type
self|mixed


## `setValue($value)`
This method sets a value to the property to be generated.

#### Arguments
- $value (mixed, required)

#### Return Type
self


## `getValue()`
This method retrieves the generated property should hold.

#### Arguments
None

#### Return Type
mixed