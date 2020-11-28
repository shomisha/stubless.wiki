# `Shomisha\Stubless\Templates\ClassMethod`

The `ClassMethod` template is used for representing methods of a class.

## `public static function name($name)`
This method is used for creating an instance of the `ClassMethod` Template and giving it a name. It is used as a named constructor.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\Templates\ClassMethod


## `setName($name)`
Sets the name the generated method should have.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated method method should have.

#### Arguments
None

#### Return Type
string


***


## `abstract($abstract)`
This method can be used for making the generated method abstract or not. It can also be used for checking whether the generated method should be abstract, if no argument is provided.

#### Arguments
- $abstract (bool, optional)

#### Return Type
self|bool


## `makeAbstract($abstract)`
Makes the method abstract or not, depending on the given argument.

#### Arguments
- $abstract (bool, required, default: `true`)

#### Return Type
self


## `isAbstract()`
Checks whether the generated method should be abstract or not.

#### Arguments
None

#### Return Type
bool



## `final($final)`
This method can be used for making the generated method final or not. It can also be used for checking whether the generated method should be final, if no argument is given.

#### Arguments
- $final (bool, optional)

#### Return Type
self|bool


## `makeFinal($final)`
Make the method final or not, depending on the given argument.

#### Arguments
- $final (bool, required, default: `true`)

#### Return Type
self


## `isFinal()`
Checks whether the generated method should be final or not.

#### Arguments
None

#### Return Type
bool


***


## `makePublic()`
Makes the class method to be generated have a `public` access modifier.

#### Arguments
None

#### Return Type
self


## `isPublic()`
Returns true if the class method to be generated is `public`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `makeProtected()`
Makes the class method to be generated have a `protected` access modifier.

#### Arguments
None

#### Return Type
self


## `isProtected()`
Returns true if the class method to be generated is `protected`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `makePrivate()`
Makes the class method to be generated have a `private` access modifier.

#### Arguments
None

#### Return Type
self


## `isPrivate()`
Returns true if the class method to be generated is `private`, false if it is not.

#### Arguments
None

#### Return Type
bool


## `setAccess($access)`
Sets the access modifier on the class method go be generated.

#### Arguments
- $access (`Shomisha\Stubless\Enums\ClassAccess`, required)

#### Return Type
self


## `getAccess()`
Returns the access modifier set on the class method to be generated.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\Enums\ClassAccess`


***


## `arguments($arguments)`
This method can be used to set the arguments the generated method would accept. It can also be used to retrieve the generated method arguments, if no argument to this method was provided.

#### Arguments
- $arguments (`Shomisha\Stubless\Templates\Argument[]`, optional)

#### Return Type
self|`Shomisha\Stubless\Templates\Argument[]`


## `addArgument($argument)`
Adds an argument to the array of arguments the generated method should accept.

#### Arguments
- $argument (`Shomisha\Stubless\Templates\Argument`, required)

#### Return Type
self


## `withArguments($arguments)`
Overrides the array of arguments the generated method should accept. This does not affect the existing imports on the method.

#### Arguments
- $arguments (`Shomisha\Stubless\Templates\Argument[]`, required)

#### Return Type
self


## `getArguments()`
Retrieves the array of arguments the generated method should accept.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\Templates\Argument[]`


***


## `return($returnType)`
This method can be used for setting a return type to the class method to be generated. It can also be used for retrieving the method return type, if no argument is passed.

#### Arguments
- $returnType (string|`Shomisha\Stubless\Utilities\Importable`, optional)

#### Return Type
self|string


## `setReturnType($returnType)`
Set the return type of the class method to be generated.

#### Arguments
- $returnType (string|`Shomisha\Stubless\Utilities\Importable`, required)

#### Return Type
self


## `getReturnType()`
Return the return type of the class method to be generated.

#### Arguments
None

#### Return Type
string|null