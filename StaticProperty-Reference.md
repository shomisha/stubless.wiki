# `Shomisha\Stubless\References\StaticProperty`

The `StaticProperty` class is used for generating PHP code that contains an object property reference.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\References\StaticProperty;
use Shomisha\Stubless\Utilities\Importable;

echo Block::fromArray([
	new StaticProperty(
		Reference::classReference(new Importable('App\Models\User')),
		'passwordHasher'
	),
	Reference::staticProperty(
		new Importable('App\Models\Post'),
		'repository'
	),
	Reference::staticProperty(
		'Comment',
		'factory'
	),
	Reference::staticProperty(
		Reference::selfReference(),
		'totalCount'
	),
	Reference::staticProperty(
		Reference::staticReference(),
		'databaseConnection'
	),
])->print();
```

And here is the output the snippet generates:

```php
<?php

use App\Models\Post;
use App\Models\User;

User::$passwordHasher;
Post::$repository;
Comment::$factory;
self::$totalCount;
static::$databaseConnection;
```

Please disregard that the generated code snippet is invalid PHP code since it lacks a class definition and a `$user` variable declaration, it is used merely as an example and Stubless only guarantees syntactic validity of the generated code, not logical.

There are two ways to create an object reference instance:
- Using the `Reference::objectProperty` factory method
- Using the direct constructor

When creating an `StaticProperty` instance you need to provide it with a `Shomisha\Stubless\References\ClassReference` instance as the first argument that represents the container that holds the object, and a string as the second argument that represents the name of the property to be referenced.
You may also pass in an instance of the `Shomisha\Stubless\References\StaticReference` class or an instance of the `Shomisha\Stubless\References\SelfReference` class, since all of these classes extend the `ClassReference` class. Additionally, you may pass in a string or an instance of the `Shomisha\Stubless\Utilities\Importable` class, each of which will be normalized to a `ClassReference` instance.

Finally, since the `ClassReference` class extends the `Shomisha\Stubless\References\Reference` class, which in turn extends the `Shomisha\Stubless\Values\AssignableValue` abstraction, all class references may be used as `AssignableValue` instances.

Here are a few examples:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\Utilities\Importable;

echo Block::fromArray([
	Block::assign(
		Reference::variable('databaseConnection'),
		Reference::staticProperty(
			Reference::staticReference(),
			'databaseConnection'
		),
	),
	Block::invokeFunction(
		'activate',
		[
			Reference::staticProperty(
				new Importable('App\Models\User'),
				'primaryAdmin'
			)
		]
	),
    Block::return(Reference::staticProperty(
        Reference::selfReference(),
        'totalCount'
    ))
])->print();
```

And here is the output produced:

```php
<?php

use App\Models\User;

$databaseConnection = static::$databaseConnection;
activate(User::$primaryAdmin);

return self::$totalCount;
``` 