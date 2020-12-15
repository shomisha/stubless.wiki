# Abstraction

**DISCLAIMER:** This document is a work in progress.

Blocks are used for specifying imperative code to be generated. What this means is that Blocks are basically used for specifying function/method bodies and other parts of PHP source code that are not class and function definitions. A piece of PHP source code that contains multiple lines can be mapped to a single instance of `Shomisha\Stubless\Blocks\Block`, which whould in turn contain multiple instances of the same class that serve as subblocks, each presenting a more granular part of that piece of PHP code.

Consider this example:

```php
use Shomisha\Stubless\Blocks\Block;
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

As you can see, the complete snippet is generated using a single Block instance, however that block contains three other blocks as its subblocks:
1) `Shomisha\Stubless\Blocks\AssignBlock`
2) `Shomisha\Stubless\Blocks\InvokeMethodBlock`
3) `Shomisha\Stubless\Blocks\ReturnBlock`

This all might sound like too much, but if this is your first time reading the docs there's probably a lot about Stubless you still haven't seen. Stick with me, go through the docs and you'll get the hang of how to use Stubless in no time.

