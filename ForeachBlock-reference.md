# `Shomisha\Stubless\ImperativeCode\ControlBlocks\Foreach`

The `ForeachBlock` class is used for generating PHP code that contains a `foreach` loop.

Here is an example of how it can be used:

```php
use Shomisha\Stubless\ImperativeCode\Block;
use Shomisha\Stubless\References\Reference;
use Shomisha\Stubless\Utilities\Importable;

$productVar = Reference::variable('product');
echo Block::foreach(Block::invokeStaticMethod(new Importable('App\Models\Product'), 'all'), $productVar)->do(Block::fromArray([

	Block::if(Block::invokeMethod($productVar, 'isExpired'))
		->then(Block::invokeMethod($productVar, 'delete'))

]))->print();
```

And here is the output it generates:

```php
<?php

use App\Models\Product;

foreach (Product::all() as $product) {
    if ($product->isExpired()) {
        $product->delete();
    }
}
```

To create an `ForeachBlock` instance you must provide it with a `Shomisha\Stubless\Contracts\Arrayable` implementation as an iterable for the loop to go through and an instance of the `Shomisha\Stubless\References\Variable` class for the variable to store each value in each iteration.

Classes that implement the `Shomisha\Stubless\Contracts\Arrayable` and can be used as the iterable in generating foreach loops are the following:

- `Shomisha\Stubless\Values\ArrayValue` (`foreach [1, 2, 3] as $value`)
- `Shomisha\Stubless\References\Variable` (`foreach $array as $value`)
- `Shomisha\Stubless\References\ObjectProperty` (`foreach $this->array as $value`)
- `Shomisha\Stubless\References\StaticProperty` (`foreach User::$array as $value`)
- `Shomisha\Stubless\ImperativeCode\InvokeFunctionBlock` (`foreach getArray() as $value`)
- `Shomisha\Stubless\ImperativeCode\InvokeMethodBlock` (`foreach $post->getArray() as $value`)
- `Shomisha\Stubless\ImperativeCode\InvokeStaticMethodBlock` (`foreach self::getArray() as $value`)

In addition to passing in the two listed arguments, you may also pass in a third argument, an instance of the `Shomisha\Stubless\Abstracts\ImperativeCode` abstract. This argument would be printed as the loop's body.

In order to avoid using the direct constructor, you may use a factory-like constructor available as a static method on the `Shomisha\Stubless\ImperativeCode\Block` class called `foreach()`.
This method accepts only the first two arguments the direct constructor does and does not accept the third, optional argument. Generating a foreach loop with no body is perfectly valid, however you may pass in the body of the loop post-instantiation using the `do()` method.

If you need access to the keys in the iterable you are looping through, you may generate a foreach loop of the following kind: `foreach ($array as $key => $value) {...}`. To do this, simply invoke the `withKey()` method on your `ForeachBlock` instance and give it an instance of the `Shomisha\Stubless\References\Variable` class. This `Variable` instance will be generated as the variable for storing keys from the iterable.


***


## `withKey($keyVariable)`
This method sets the variable for storing the keys in the `foreach` loop. Removes any previously set key variable from the generated foreach loop if null is passed in.

#### Arguments
- $keyVariable (`Shomisha\Stubless\References\Reference`|null, required)

#### Return Type
self


## `do($body)`
This method sets the body of the foreach loop to be generated. If null is passed in it will remove any previously set body from the loop to be generated.

#### Arguments
- $body (`Shomisha\Stubless\Abstracts\ImperativeCode`|null, required)

#### Return Type
self