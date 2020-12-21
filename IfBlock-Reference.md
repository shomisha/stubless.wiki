# `Shomisha\Stubless\ImperativeCode\ControlBlocks\IfBlock`

The `IfBlock` class is used for generating PHP code that contains an `if` statement, with multiple `elseif` and a single `else` statements, all of which are optional.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\Comparisons\Comparison;
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;

$userVar = Reference::variable('user');
$idVar = Reference::variable('id');
echo Block::if(Block::invokeMethod($userVar, 'looksYoung'))->then(Block::fromArray([
	Block::assign($idVar, Block::invokeMethod($userVar, 'requestID')),

	Block::if(Comparison::lesserThan(
		Block::invokeMethod($idVar, 'readAge'),
		21
	))->then(Block::invokeFunction('denyAccess'))
	  ->else(Block::invokeFunction('grantAccess'))
	
]))->print();
```

And here is the output generated:

```php
<?php

if ($user->looksYoung()) {
    $id = $user->requestID();
    if ($id->readAge() < 21) {
        denyAccess();
    } else {
        grantAccess();
    }
}
```

To create an `IfBlock` instance you must provide it with an instance of the `Shomisha\Stubless\Values\AssignableValue` to serve as the condition of the generated if block.
In addition, you may give it an instance of the `Shomisha\Stubless\Abstractions\ImperativeCode` class which will serve as the body of the block.

In order to avoid using the direct constructor, you may use a factory-like constructor available as a static method on the `Shomisha\Stubless\ImperativeCode\Block` called `if()`.
Unlike the direct constructor, this method accepts only a single parameter, the `AssignableValue` to be used as the condition for the if statement. You may give the block a body using the `then()` method, once you have already created an instance. It is also perfectly valid to generate the if block without any body.

Once you have an instance of the `IfBlock` class, you may add it elseif blocks and a single else block. To add an elseif statement you may utilize the `elseif()` method which accepts two arguments: an instance of the `AssignableValue` abstraction to be used as the condition, and an instance of the `ImperativeCode` abstraction to be used as the body of the elseif. This method also accepts any value that can be safely normalized to an `AssignableValue` instance as the first parameter, as the normalization would be handled automatically.
To add an else statement you may use the `else()` method, which accepts only an instance of the `ImperativeCode` abstraction for the else block body.


***


## `then($body)`
This method sets the body on the if statement to be generated. It only sets the body of the first `if` statement without affecting elseif and else statements. If `null` is provided to the method, any previously set body would be removed from it.


#### Arguments
- $body (`Shomisha\Stubless\Abstractions\ImperativeCode`|null, required)

#### Return Type
self


## `elseif($condition, $body)`
This method adds a new elseif block to the printed if statement. If null is passed in as the second argument, the generated elseif statement would be empty but it would still be generated.

#### Arguments
- $condition (`Shomisha\Stubless\Values\AssignableValue`, required)
- $body (`Shomisha\Stubless\Abstractions\ImperativeCode`|null, required)

#### Return Type
self


## `else($body)`
This method adds an else block to the if statement. If null is passed in as the `$body` argument the else statement will **NOT** be printed.

#### Arguments
- $body (`Shomisha\Stubless\Abstractions\ImperativeCode`|null, required)

#### Return Type
 self