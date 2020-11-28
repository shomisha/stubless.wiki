# `Shomisha\Stubless\Templates\UseStatement`

The `UseStatement` template is used for representing `use` statements for importing classes into your PHP script.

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


### `setAs($as)`
Sets the alias that should be used for importing the class.

#### Arguments
- $as (string, required)

#### Return Type
self


### `getAs()`
Returns the alias the class should be imported with.

#### Arguments
None

#### Return Type
string