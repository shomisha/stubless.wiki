# `Shomisha\Stubless\ImperativeCode\ControlBlocks\WhileBlock`

The `WhileBlock` class is used for generating PHP code that contains a `while` block.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\Comparisons\Comparison;
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;

$counterVar = Reference::variable('counter');
echo Block::fromArray([
	Block::assign($counterVar, 1),

	Block::while(Comparison::lesserThanEquals($counterVar, 10))->do(Block::fromArray([

		Block::invokeFunction('doSomething'),
		Block::invokeFunction('incrementCounter', [$counterVar])

	])),
])->print();
```

And here is the output it generates: 

```php
<?php

$counter = 1;
while ($counter <= 10) {
    doSomething();
    incrementCounter($counter);
}
```

To create an `WhileBlock` instance you must provide it with an `Shomisha\Stubless\Values\AssignableValue` abstraction to serve as the condition, and optionally an instance of the `Shomisha\Stubless\Abstractions\ImperativeCode` abstract to serve as the body. It is perfectly valid to instantiate a `WhileBlock` class without a body and generate it with an empty body, or add it a body post-instantiation using the `do()` method.

Additionally, you may create a `WhileBlock` instance using the factory-like constructor available as a static method of the `Shomisha\Stubless\ImperativeCode\Block` class called `while()`. This method accepts only an `AssignableValue` instance for the `WhileBlock` condition, and no other arguments. You may also pass any value that can be safely normalized to an `AssignableValue` instance to this factory method and the value will be automatically normalized.


***


## `do($body)`
This method is used for setting a body to the while loop to be generated. If null is provided, the loop will have an empty body.

#### Arguments
- $body (`Shomisha\Stubless\Abstractions\ImperativeCode`|null, required)

#### Return Type
self