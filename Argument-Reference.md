# `Shomisha\Stubless\DeclarativeCode\Argument`

The `Argument` template is used for arguments that can be passed to class methods.

## `public static function name($name)`
This method is used for creating an instance of the `Argument` Template and giving it a name. It is used as a named constructor.
In this case, this is the name of the variable the argument will get passed as.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\DeclarativeCode\Argument`


## `setName($name)`
Sets the name the generated argument should have. In this case, this is the name of the variable the argument will get passed as.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated argument should have. In this case, this is the name of the variable the argument will get passed as.

#### Arguments
None

#### Return Type
string


***


## `type($type)`
This method can be used for setting a type to the argument to be generated. It can also be used for retrieving the property type, if no argument is passed.

#### Arguments
- type (string|`Shomisha\Stubless\Utilities\Importable`, optional)

#### Return Type
self|string


## `setType($type)`
Set the type of the argument to be generated.

#### Arguments
- $type (string|`Shomisha\Stubless\Utilities\Importable`, required)

#### Return Type
self


## `getType()`
Return the type of the argument to be generated.

#### Arguments
None

#### Return Type
string|null


***


## `value($value)`
This method can be used for setting value to the argument to be generated. It can also be used for retrieving the value of the argument to be generated, if no argument is provided to the method.

#### Arguments
- $value (mixed, optional)

#### Return Type
self|mixed


## `setValue($value)`
This method sets a value to the argument to be generated.

#### Arguments
- $value (mixed, required)

#### Return Type
self


## `getValue()`
This method retrieves the value the generated argument should hold.

#### Arguments
None

#### Return Type
mixed