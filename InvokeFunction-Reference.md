# `Shomisha\Stubless\ImperativeCode\InvokeFunctionBlock`

The `InvokeFunctionBlock` class is used for generating PHP code that invokes a function.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;

echo Block::invokeFunction('redirect')
        ->chain('route', ['admin.users.index'])
        ->chain('with', ['success', 'User successfully created.'])
        ->print();
```

And here is the output the snippet above produces:

```php
<?php

redirect()->route('admin.users.index')->with('success', 'User successfully created.');
```

All invocation blocks extend the `Shomisha\Stubless\ImperativeCode\InvokeBlock` abstract class. This class gives its children the means to keep track of the name of the invocable function/method, and to keep track of the arguments provided to the invocation. In addition, it also gives them the mechanisms for chaining method calls onto the first invocation. This functionality is described in the reference below.

In order to create an `InvokeFunctionBlock` instance you must provide a string that represents the name of the function to invoke, and an array of arguments to be passed into the invocation.
The elements of the array that contains the arguments for the invocation may be either instances of the `AssignableValue` abstract, or anything else that can be safely normalized to the said abstract. Values that can be safely normalized include PHP prime values (integers, floats, strings, booleans and arrays). 
If you are passing a raw array within the array that is the second argument to the `InvokeFunctionBlock` instantiation, the array may not contain any values that cannot be normalized to an `AssignableValue` instance.

In order to avoid using the constructor directly to create an `InvokeFunctionBlock` instance, you may use the factory-like named constructor available as a static method
on the [`Shomisha\Stubless\ImperativeCode\Block`](https://github.com/shomisha/stubless/wiki/Block-Reference#invokefunctionname-arguments) class.
This method expects all the same arguments the default constructor expects.


***


## `chain($name, $arguments)`
This method is used for adding a chained invocation to the parent `InvokeFunctionBlock` instance.
In addition, it can be used for fetching the chained method block already set on the `InvokeFunctionBlock` instance, should no string be provided as the first argument.

#### Arguments
- $name (string, optional)
- $arguments (array, optional)

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `setChain($chainedMethod)`
This method sets an instance of the `ChainedMethodBlock` as the next block in chain. It can also set null as the next chain in block, in which case the generated code would not contain a chained method invocation.

#### Arguments
- $chainedMethod (`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null, required)

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `getChainedMethod()`
This method returns the `Shomisha\Stubless\ImperativeCode\ChainedMethodBlock` instance that's set on the `InvokeFunctionBlock` instance, or null provided nothing is set.

#### Arguments
none

#### Return Type
`Shomisha\Stubless\ImperativeCode\ChainedMethodBlock`|null


## `hasChainedMethod()`
Returns true if the `InvokeFunctionBlock` instance has a chain block, false if it does not.

#### Arguments
none

#### Return Type
bool