# Abstraction

**DISCLAIMER:** This document is a work in progress. It may also link to some documents that are not yet created.

Blocks are used for specifying imperative code to be generated. What this means is that Blocks are basically used for specifying function/method bodies and other parts of PHP source code that are not class and function definitions. A piece of PHP source code that contains multiple lines can be mapped to a single instance of `Shomisha\Stubless\ImperativeCode\Block`, which would in turn contain multiple instances of the `Shomisha\Stubless\Abstracitons\ImperativeCode` that serve as code pieces, each presenting a more granular part of that block of PHP code.

Consider this example:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\ClassReference;
use Shomisha\Stubless\References\Variable;
use Shomisha\Stubless\Utilities\Importable;
use Shomisha\Stubless\Values\Value;

$userVar = Variable::name('user');
$block = Block::fromArray([
    Block::assign(
        $userVar,
        Block::invokeStaticMethod(
        ClassReference::name(new Importable('App\Models\User')),
        'make'
        )   
    ),
    Block::invokeMethod(
        $userVar,
        'forceFill',
        [
            Value::array([
                'first_name' => 'Misa',
                'last_name' => 'Kovic',
                'github_url' => 'https://github.com/shomisha'
            ])
        ]
    )->chain('save'),
    Block::return(
        Block::invokeFunction('redirect')->chain('route', ['users.index'])
    )
]);

echo $block->print();
```

Which produces the following output:

```php
<?php

$user = User::make();
$user->forceFill(['first_name' => 'Misa', 'last_name' => 'Kovic', 'github_url' => 'https://github.com/shomisha'])->save();

return redirect()->route('users.index');
```

As you can see, the complete snippet is generated using a single Block instance, however that block contains three other `ImperativeCode` instances as its elements:
1) [`Shomisha\Stubless\ImperativeCode\AssignBlock`](https://github.com/shomisha/stubless/wiki/AssignBlock-Reference)
2) [`Shomisha\Stubless\ImperativeCode\InvokeMethodBlock`](https://github.com/shomisha/stubless/wiki/InvokeMethodBlock-Reference)
3) [`Shomisha\Stubless\ImperativeCode\ReturnBlock`](https://github.com/shomisha/stubless/wiki/ReturnBlock-Reference)

This all might sound like too much, but if this is your first time reading the docs there's probably a lot about Stubless you still haven't seen. Stick with me, go through the docs and you'll get the hang of how to use Stubless in no time.

# Usage

Blocks actually extend Templates under the hood, which means they also have access to the `print(): string` and `save(string $filename): bool` methods. Other than that, they are very different and Blocks are used for generating imperative code.

There are two ways of using blocks:

1) As class method/function bodies
2) As standalone code block

## 1. Using blocks as function/method bodies

The `Shomisha\Stubless\Templates\ClassMethod` Template can contain an instance of the `Shomisha\Stubless\ImperativeCode\Block` instance to be used as the method body. Check [the reference doc](https://github.com/shomisha/stubless/wiki/ClassMethod-Reference) to see how you can pass a Block to a ClassMethod and use it as the method's body. Additionally, check out the example below.

```php
<?php

require_once 'vendor/autoload.php';

use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\References\Variable;
use Shomisha\Stubless\Templates\Argument;
use Shomisha\Stubless\Templates\ClassMethod;
use Shomisha\Stubless\Templates\ClassTemplate;
use Shomisha\Stubless\Utilities\Importable;


$class = ClassTemplate::name('UsersController')->extends(new Importable('App\Http\Controllers\Controller'));
$storeMethod = ClassMethod::name('store')->arguments([
	$requestArgument = Argument::name('request')->type(new Importable('App\Http\Requests\UserRequest')),
	$userArgument = Argument::name('user')->type(new Importable('App\Models\User'))
]);

$requestVar = Variable::fromArgument($requestArgument);
$userVar = Variable::fromArgument($userArgument);

$methodBody = Block::fromArray([
	Block::invokeMethod(Reference::this(), 'authorize', ['create', $userVar])
]);

$userProperties = ['first_name', 'last_name', 'email', 'birth_date', 'birth_city'];
foreach ($userProperties as $property) {
	$methodBody->addCode(Block::assign(
		Reference::objectProperty($userVar, $property),
		Block::invokeMethod($requestVar, 'input', [$property])
	));
}

$methodBody->addCode(Block::invokeMethod($userVar, 'save'));

$methodBody->addCode(Block::return(
	Block::invokeFunction('redirect')->chain('route', ['admin.users.index'])->chain('with', ['success', 'User successfully created.'])
));

$storeMethod->body($methodBody);

echo $class->addMethod($storeMethod)->print();
```

And this is the output it produces:

```php
<?php

use App\Http\Controllers\Controller;
use App\Http\Requests\UserRequest;
use App\Models\User;

class UsersController extends Controller
{
    public function store(UserRequest $request, User $user)
    {
        $this->authorize('create', $user);
        $user->first_name = $request->input('first_name');
        $user->last_name = $request->input('last_name');
        $user->email = $request->input('email');
        $user->birth_date = $request->input('birth_date');
        $user->birth_city = $request->input('birth_city');
        $user->save();

        return redirect()->route('admin.users.index')->with('success', 'User successfully created.');
    }
}
```

See how the Block is only printed as the body for the `store` method? That's because it was given to the method to serve as its body, and the `print()` method was called on the class. It could also be called on the `$storeMethod` instance and it would produce the complete method definition and the Block as its body.

## 2. Printing/saving standalone blocks

In addition to using Blocks as class method/function bodies, they can be used for printing regular PHP scripts not wrapped within a method/function. To do this simply prepare the Block instance in the same way you would if it were to serve as a method/function body, and call `print()` or `save($fileName)` directly on the Block instance.

Check it out:

```php
<?php

require_once 'vendor/autoload.php';

use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Variable;
use Shomisha\Stubless\Utilities\Importable;

$userVar = Variable::name('user');
$block = Block::fromArray([
	Block::assign(
		$userVar,
		Block::instantiate(new Importable('App\Models\User'))
	),
	Block::invokeMethod(
		$userVar,
		'setFirstName',
		['Misa']
	),
	Block::invokeMethod(
		$userVar,
		'setLastName',
		['Kovic']
	),
	Block::invokeMethod(
		$userVar,
		'setEmail',
		['misa95kovic@gmail.com']
	),
]);

$block->addCode(Block::invokeMethod(
	$userVar,
	'notifyAccountCreated'
));

echo $block->print();
```

And the output produced by the example:

```php
<?php

use App\Models\User;

$user = new User();
$user->setFirstName('Misa');
$user->setLastName('Kovic');
$user->setEmail('misa95kovic@gmail.com');
$user->notifyAccountCreated();
```

## Preparing the Block

As stated earlier, a Block consists of an array of `ImperativeCode` instances. In other words, in order to print a Block you need to fill it with other Blocks. This can be done using a named constructor and setters on the Block instance you are constructing, but you should check the [Block reference doc](https://github.com/shomisha/stubless/wiki/Block-Reference) for a more detailed explanation of those methods.

Well now that you know you need to fill a Block with `ImperativeCode`, how do you create those instances? There are multiple types of Code that all inherit the `Shomisha\Stubless\Abstractions\ImperativeCode` class and all of them can be used as Code instances within a parent block. Here are some examples (hint: all the examples are linked to their respective reference docs):

- [`Shomisha\Stubless\ImperativeCode\AssignBlock`](https://github.com/shomisha/stubless/wiki/AssignBlock-Reference)
```php
echo Block::assign(Variable::name('test', Value::integer(5))->print()); // generates "<?php $test = 5;"
```
- [`Shomisha\Stubless\ImperativeCode\InvokeMethodBlock`](https://github.com/shomisha/stubless/wiki/InvokeMethodBlock-Reference)
```php
echo Block::invokeMethod(Reference::this(), 'setActive', [true])->print(); // generates "<?php $this->setActive(true);"
```
- [`Shomisha\Stubless\ImperativeCode\ReturnBlock`](https://github.com/shomisha/stubless/wiki/ReturnBlock-Reference)
```php
echo Block::return(Value::boolean(true))->print(); // generates "<?php return true;"
```

There are a few more types of Code instances than the ones listed, and there will be a lot more in the future. You can see all of the available Code types in the [main reference doc](https://github.com/shomisha/stubless/wiki/Reference).

In addition to Code, you may make use of other classes that represent pieces of the PHP source code such as:
- [`Shomisha\Stubless\Values\Value`](https://github.com/shomisha/stubless/wiki/Value-Reference)
```php
echo Value::array([1, 2, 3])->print(); // generates "<?php [1, 2, 3];"
```
- [`Shomisha\Stubless\References\Reference`](https://github.com/shomisha/stubless/wiki/Reference-Reference)
```php
echo Reference::staticProperty('SomeClass', 'someProperty')->print(); // generates "<?php SomeClass::$someProperty;"
```

These classes are used for letting Stubless know you need to print a PHP readable array notation, or that you need to print a reference to an object property, or that you need to print `$this` in the code you're generating, etc. Again, all the examples are linked to their respective reference docs, so be sure to check those out too, and you can get an overview of all the available supporting classes in the [main reference doc](https://github.com/shomisha/stubless/wiki/Reference).