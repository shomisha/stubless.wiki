# `Shomisha\Stubless\ImperativeCode\InvokeStaticMethodBlock`

The `InvokeStaticMethodBlock` class is used for generating PHP code that invokes a static method upon a class.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\Utilities\Importable;

echo Block::invokeStaticMethod(
	Reference::classReference(new Importable('App\Models\User')),
	'findById',
	[5]
)->chain('deactivate')->print();
```

And here is the output the snippet above produces:

```php
<?php

use App\Models\User;

User::findById(5)->deactivate();
```

All invocation blocks extend the `Shomisha\Stubless\ImperativeCode\InvokeBlock` abstract class. This class gives its children the means to keep track of the name of the invocable function/method, and to keep track of the arguments provided to the invocation. In addition, it also gives them the mechanisms for chaining method calls onto the first invocation. This functionality is described in the reference below.

In addition to keeping track of the name and arguments, the `InvokeStaticMethodBlock` also contains a `Shomisha\Stubless\References\ClassReference` instance that represents the class the method should be called upon.

In order to create an `InvokeStaticMethodBlock` instance you must provide an instance of the `Shomisha\Stubless\References\ClassReference` class as the class the method should be called upon, a string that represents the name of the method to invoke, and an array of arguments to be passed into the invocation.
The elements of the array that contains the arguments for the invocation may be either instances of the `AssignableValue` abstract, or anything else that can be safely normalized to the said abstract. Values that can be safely normalized include PHP prime values (integers, floats, strings, booleans and arrays). 
If you are passing a raw array within the array that is the third argument to the factory-like method, the array may not contain any values that cannot be normalized to an `AssignableValue` instance.

In order to avoid using the constructor directly to create an `InvokeStaticMethodBlock` instance, you may use the factory-like named constructor available as a static method
on the [`Shomisha\Stubless\ImperativeCode\Block`](https://github.com/shomisha/stubless/wiki/Block-Reference#invokestaticmethodclass-name-arguments) class.
This method expects all the same arguments the default constructor expects.


***


## `chain($name, $arguments)`
This method is used for adding a chained invocation to the parent `InvokeStaticMethodBlock` instance.
In addition, it can be used for fetching the chained method block already set on the `InvokeStaticMethodBlock` instance, should no string be provided as the first argument.

#### Arguments
- $name (string, optional)
- $arguments (array, optional)

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `setChain($chainedMethod)`
This method sets an instance of the `ChainedMethodBlock` as the next invocation in chain. It can also set null as the next chain, in which case the generated code would not contain a chained method invocation.

#### Arguments
- $chainedMethod (`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null, required)

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `getChainedMethod()`
This method returns the `Shomisha\Stubless\ImperativeCode\ChainedMethodBlock` instance that's set on the `InvokeStaticMethodBlock` instance, or null provided nothing is set.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `hasChainedMethod()`
Returns true if the `InvokeStaticMethodBlock` instance has a chain block, false if it does not.

#### Arguments
none

#### Return Type
bool