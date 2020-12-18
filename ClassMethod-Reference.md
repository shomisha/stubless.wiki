# `Shomisha\Stubless\DeclarativeCode\ClassMethod`

The `ClassMethod` template is used for representing methods of a class.

## `public static function name($name)`
This method is used for creating an instance of the `ClassMethod` Template and giving it a name. It is used as a named constructor.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\DeclarativeCode\ClassMethod`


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


## `static($isStatic)`
This method can be used for making the class method to be generated static or not. It can also be used for checking whether the method is static, provided no argument is passed to it.

#### Arguments
- $isStatic (bool, optional)

#### Return Type
self|bool


## `makeStatic($isStatic)`
This method can make the method static or not, depending on the argument passed in.

#### Arguments
- $isStatic (bool, required, default: `true`)

#### Return Type
- self


## `isStatic()`
This method returns `true` if the method is static, `false` if it is not.

#### Arguments
None

#### Return Type
bool


***


## `arguments($arguments)`
This method can be used for setting the arguments the generated method will accept. It can also be used for retrieving the arguments the generated method will accept, provided no arguments are passed into the called method.

#### Arguments
- $arguments (`Shomisha\Stubless\DeclarativeCode\Argument[]`, optional)

#### Return Type
self|`Shomisha\Stubless\DeclarativeCode\Argument[]`


## `addArgument($argument)`
This method can be used for adding an argument to the array of arguments the generated method should accept.

#### Arguments
- $argument (`Shomisha\Stubless\DeclarativeCode\Argument`, required)

#### Return Type
self


## `removeArgument($argumentName)`
This method can be used for removing an argument by its name from the array of arguments the generated method should accept.

#### Arguments
- $argumentName (string, required)

#### Return Type
self


## `withArguments($arguments)`
This method can be used for overriding any arguments already set on the method to be generated. This method does not affect the import statements already set on the method in any case.

#### Arguments
- $arguments (`Shomisha\Stubless\DeclarativeCode\Argument[]`, required)

#### Return Type
self


## `getArguments()`
This method can be used for retrieving the array of arguments the generated method should accept.

#### Arguments
None

#### Return Type
`Shomisha\Stubless\DeclarativeCode\Argument[]`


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


***


## `body($body)`
This method can be used for setting the body to the class method to be generated. It can also be used for retrieving the method body, if no argument is passed.

#### Arguments
- $body (`Shomisha\Stubless\ImperativeCode\Block`, optional)

#### Return Type
self|`Shomisha\Stubless\ImperativeCode\Block`|null


## `setBody($body)`
Sets the body on the class method to be generated.


#### Arguments
- $body (`Shomisha\Stubless\ImperativeCode\Block`, required)

#### Return Type
self


## `getBody()`
Returns the body from the class method to be generated.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\ImperativeCode\Block`|null


## `hasBody()`
Returns `true` if the class method to be generated has a body set, returns `false` otherwise.

#### Arguments
none

#### Return Type
bool