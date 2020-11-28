# `Shomisha\Stubless\Templates\Constant`

The `Constant` template is used for representing constants. Note that this class cannot be used for representing constants that belong to a class.

## `public static function name($name)`
This method is used for creating an instance of the `UseStatement` Template and giving it a name. It is used as a named constructor.
In this case, the name is the class being imported.

#### Arguments
- $name (string, required)

#### Return type
`Shomisha\Stubless\Templates\UseStatement`


## `setName($name)`
Sets the name the generated class should have. In this case, the name is the class being imported.

#### Arguments
- $name (string, required)

#### Return Type
self


## `getName()`
Returns the name the generated use statement should have. In this case, the name is the class being imported.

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