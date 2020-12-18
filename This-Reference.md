# `Shomisha\Stubless\References\This`

The `This` class is used for generating PHP code that contains the `$this` self-pointing reference.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use \Shomisha\Stubless\References\This;
use Shomisha\Stubless\References\Variable;

echo Block::fromArray([
	Block::invokeMethod(
		Reference::this(),
		'doSomething'
	),
	Block::assign(
		Reference::objectProperty(
			new This(),
			'isActive'
		),
		true
	),
    Block::return(Variable::name('this')),
])->print();
```

And here is the output the code snippet produces:

```php
<?php

$this->doSomething();
$this->isActive = true;
return $this;
```

Please disregard that the generated code snippet is invalid PHP code since it lacks a class definition, it is used merely as an example and Stubless only guarantees syntactic validity of the generated code, not logical.

There are three ways to create an instance of the `This` class:
- Using the `Reference::this()` factory method
- Using the direct constructor

In addition to utilizing the `This` reference class, you may also use the `Variable` class and set its name to `this`. This would not create an instance of the `This` class, but it would provide the same generated result.

Please note that since the `This` class extends the `Variable` class, it is also a `Shomisha\Stubless\Contracts\AssignableContainer` implementation. This means it is possible to assign values to a `$this` variable in the PHP code you generate. Although that code is syntactically valid, it is illegal PHP code and the script you would generate in such a manner would not work.