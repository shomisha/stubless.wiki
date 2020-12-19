# `Shomisha\Stubless\Values\AssignableValue`

The `AssignableValue` class is an abstract which serves as a prototype for classes that are used for generating PHP code that can be assigned to containers, used as invocation arguments and used as return values from functions/methods.

The classes that extend the `AssignableValue` abstract are the following:

- `Shomisha\Stubless\ImperativeCode\InvokeBlock`
- `Shomisha\Stubless\References\Reference`
- `Shomisha\Stubless\Values\Value`

The classes that depend on the `AssignableValue` abstract are the following:

- `Shomisha\Stubless\ImperativeCode\AssignBlock`

`AssignableValue` instances can be used to generate assignment code blocks.

- `Shomisha\Stubless\ImperativeCode\InvokeBlock`

`AssignableValue` instances can be used as arguments for the generated invoke block.

- `Shomisha\Stubless\ImperativeCode\ReturnBlock`

`AssignableValue` instances can be used as return values for the generated return block.

Here are some examples of how you can use different `AssignableValue` instances with the blocks that require them:


```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\Utilities\Importable;

echo Block::fromArray([
	Block::assign(
		Reference::variable('user'),
		Block::invokeStaticMethod(new Importable('App\Models\User'), 'first') // The InvokeStaticMethodBlock instance is used as an AssignableValue instance and assigned to a variable
	),
	Block::invokeMethod(
		Reference::this(),
		'talkTo',
		[
			Reference::variable('somebodyElse') // The Variable instance is used as an AssignableValue instance add used as an invocation argument
		]
	),
	Block::return(
		Block::invokeFunction('response') // The InvokeFunctionBlock instance is used as an AssignableValue and returned
	)
])->print();
```

And here is the output produced by the snippet:


```php
<?php

use App\Models\User;

$user = User::first();
$this->talkTo($somebodyElse);

return response();
```


***


## `public static function normalize($value)`
Normalizes a value to an instance of the `AssignableValue` abstract. This method accepts any PHP prime value, or any object that belongs to a class which extends the `AssignableValue` abstract.

#### Arguments
- $value (mixed, required)

#### Return Type
`Shomisha\Stubless\References\AssignableValue`