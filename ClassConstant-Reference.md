# `Shomisha\Stubless\Templates\ClassConstant`

The `ClassConstant` template is used for representing constants that belong to a class.

## `public static function name($name)`
This method is used for creating an instance of the `UseStatement` Template and giving it a name. It is used as a named constructor.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\Templates\UseStatement`


## `setName($name)`
Sets the name the generated class should have.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated use statement should have.

#### Arguments
None

#### Return Type
string


***


### `value($value)`
This method can be used for setting value to the constant to be generated. It can also be used for retrieving the value of the constant to be generated, if no argument is provided.

#### Arguments
- $value (mixed, optional)

#### Return Type
self|mixed


### `setValue($value)`
This method sets a value to the constant to be generated.

#### Arguments
- $value (mixed, required)

#### Return Type
self


### `getValue()`
This method retrieves the generated constant should hold.

#### Arguments
None

#### Return Type
mixed


***


### `makePublic()`
Makes the class constant to be generated have a `public` access modifier.

#### Arguments
None

#### Return Type
self


### `isPublic()`
Returns true if the class constant to be generated is `public`, false if it is not.

#### Arguments
None

#### Return Type
bool


### `makeProtected()`
Makes the class constant to be generated have a `protected` access modifier.

#### Arguments
None

#### Return Type
self


### `isProtected()`
Returns true if the class constant to be generated is `protected`, false if it is not.

#### Arguments
None

#### Return Type
bool


### `makePrivate()`
Makes the class constant to be generated have a `private` access modifier.

#### Arguments
None

#### Return Type
self


### `isPrivate()`
Returns true if the class constant to be generated is `private`, false if it is not.

#### Arguments
None

#### Return Type
bool


### `setAccess($access)`
Sets the access modifier on the class constant go be generated.

#### Arguments
- $access (`Shomisha\Stubless\Enums\ClassAccess`, required)

#### Return Type
self


### `getAccess()`
Returns the access modifier set on the class constant to be generated.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\Enums\ClassAccess`