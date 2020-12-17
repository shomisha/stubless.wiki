# `Shomisha\Stubless\ImperativeCode\AssignBlock`

The `AssignBlock` class is used for generating PHP code that assigns something to a variable or class/method property.

Here is an example of how it works:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Variable;

echo Block::assign(
	Variable::name('user'),
	'fetch-user-somehow'
)->print();
```

This snippet generates the following PHP code:

```php
<?php

$user = 'fetch-user-somehow';
```

To create an `AssignBlock` instance you must provide an implementation of the [`Shomisha\Stubless\Contracts\AssignableContainer`](https://github.com/shomisha/stubless/wiki/AssignableContainer-Reference) contract  and a [`Shomisha\Stubless\Values\AssignableValue`](https://github.com/shomisha/stubless/wiki/AssignableValue-Reference) instance.
You can read more about these classes at their own respective reference docs.

In order to avoid using the constructor directly to create an `AssignBlock` instance, you may used the factory-like constructor available as a static method on the [`Shomisha\Stubless\ImperativeCode\Block`](https://github.com/shomisha/stubless/wiki/Block-Reference#public-static-function-assignvariable-value) class.
This factory-like method accepts either an implementation of the `AssignableContainer` contract, or a string as the first argument. In case you provide a string, an instance of the [`Shomisha\Stubless\References\Variable`](https://github.com/shomisha/stubless/wiki/Variable-Reference) will be automatically created using the string as the name of the variable.

The second argument may either be an instance of the `AssignableValue` abstract, or anything else that can be safely normalized to the said abstract. Values that can be safely normalized include PHP prime values (integers, floats, strings, booleans and arrays). 
If you are passing a raw array as the second argument to the factory-like method, the array may not contain any values that cannot be normalized to an `AssignableValue` instance. 

This class does not contain any methods other than the constructor at the time of writing, therefore there is no need for a method reference.
