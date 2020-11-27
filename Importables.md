# Importables

I like to think of Importables as an auto-import feature IDE's use. Importables are a mechanism that allows you to type hint something with a short class name and import that class's FQCN in one go. Additionally, you could go a step further and type hint using an alias, and import the type-hinted class using that alias.

Importables work not only with type hinting, but basically anywhere where you have a class name. This includes class parents, interfaces your class may implement, traits it may use and type hints on class properties, method return types and method arguments.

In order to achieve this, all you need to do when setting a class somewhere is pass it as a new instance of the `Shomisha\Stubless\Utilities\Importable`. The `Importable::__construct(string $fqcn, string $alias = null)` constructor accepts a single, mandatory argument, the fully qualified class name of the class you are using, and will handle everything on its own, both the import and setting the class short name to where you passed it in. Optionally, the Importable can be instantiated using another argument, the alias to use when importing the class. In this case, the alias would be set instead of the actual class name, and the class would be imported using the provided alias.

Another thing to keep in mind is that Importables will not duplicate themselves. In other words, if you pass in multiple Importables wrapped around the same class, that class will be imported only once. However, if you pass in Importables wrapped around the same class, sometimes with an alias and sometimes without, you will get different behaviour based on the order of the Importables used. It is advised that you do not use Importables like that as you are highly likely to experience unwanted behaviour.

Here is an example of how to use Importables:


```php
<?php

require_once 'vendor/autoload.php';

use App\Enums\Gender;
use Shomisha\Stubless\Templates\ClassMethod;
use Shomisha\Stubless\Templates\ClassProperty;
use Shomisha\Stubless\Templates\ClassTemplate;
use Shomisha\Stubless\Utilities\Importable;

$class = ClassTemplate::name('Person')
	->setNamespace('App\Entities')
	->extends(new Importable('App\Entities\HumanBeing'))
	->implements([new Importable('App\Contracts\HumanBeing', 'HumanBeingContract')]);

$class->addProperty(
	ClassProperty::name('gender')->type(new Importable(Gender::class))
);

$class->addMethod(
	ClassMethod::name('walk')->return(new Importable('App\Actions\Movement'))
)->addMethod(
	ClassMethod::name('run')->return(new Importable('App\Actions\Movement'))
);

echo $class->print();
```

And here is the output the test script creates:

```php
<?php

namespace App\Entities;

use App\Actions\Movement;
use App\Contracts\HumanBeing as HumanBeingContract;
use App\Entities\HumanBeing;
use App\Enums\Gender;

class Person extends HumanBeing implements HumanBeingContract
{
    public Gender $gender;

    public function walk() : Movement
    {
    }

    public function run() : Movement
    {
    }
}
```

Pay attention to how the `App\Contracts\HumanBeing` was imported using the `HumanBeingContract` alias, and the interface the class implements is referenced using only the alias. Further more, notice that the `App\Actions\Movement` class was imported only once, despite being passed in as an Importable two times. Finally, take note of how the `App\Enums\Gender` class was imported. It was imported in the generator script and then passed to the importable like this: `new Importable(Gender::class)`. This is also valid because passing an imported class this way returns its FQCN, not only its short name, and this is what the Importable constructor expects.