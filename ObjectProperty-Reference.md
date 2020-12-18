# `Shomisha\Stubless\References\ObjectProperty`

The `ObjectProperty` class is used for generating PHP code that contains an object property reference.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\ObjectProperty;
use Shomisha\Stubless\References\Reference;

echo Block::fromArray([
	Reference::objectProperty(
		Reference::this(),
		'first_name'
	),
	new ObjectProperty(
		Reference::variable('user'),
		'last_name'
	),
	Reference::objectProperty(
		Reference::objectProperty(Reference::this(), 'connection'),
		'pdo'
	),
    Reference::objectProperty(
        Reference::staticProperty('User', 'connection'),   
        'table'    
    )
])->print();
```

And here is the output the snippet generates:

```php
<?php

$this->first_name;
$user->last_name;
$this->connection->pdo;
User::$connection->table;
```

Please disregard that the generated code snippet is invalid PHP code since it lacks a class definition and a `$user` variable declaration, it is used merely as an example and Stubless only guarantees syntactic validity of the generated code, not logical.

There are two ways to create an object reference instance:
- Using the `Reference::objectProperty` factory method
- Using the direct constructor

When creating an `ObjectProperty` instance you need to provide it with a `Shomisha\Stubless\References\Variable` instance as the first argument that represents the container that holds the object, and a string as the second argument that represents the name of the property to be referenced.
You may also pass in another instance of the `ObjectProperty` class, an instance of the `Shomisha\Stubless\References\StaticProperty` or the `Shomisha\Stubless\References\This` class, since all of these classes extend the `Variable` class.

By passing in another instance of the `ObjectProperty` or `StaticProperty` classes you would basically be printing the reference to a nested object property, such as the last two examples in the generated snippet above.
