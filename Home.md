# Stubless

## Note: PHP 8.0 support is introduced in version 1.4.1

Stubless is a package for generating PHP source code using a readable, fluent, object-oriented API, and without the usage of any stubs. 
It is ideal for generator commands and takes away the need for manipulating strings when programmatically generating PHP code.

It works with Template and Block classes. The PHP code Stubless generates is broken down into pieces of source code, and all of the pieces are represented using Template and Block instances, where Templates are used for representing declarative code while Blocks are used for representing implerative code. All of the templates and blocks can be printed into a regular string inside a PHP script, or can be saved to a file on the disk. 

Stubless is designed to mainly support generating PHP classes, and in general it was designed to support generating object-oriented PHP. Although Blocks can be printed or saved on their own, as non-object-oriented PHP scripts, this sort of code generation is not supported, and thus not documented nor properly tested.

The package heavily relies on the [nikic/php-parser](https://github.com/nikic/php-parser) library. This library provides mechanisms for generating PHP code, and Stubless is basically a wrapper around it that provides a fluent API (I can't say the API is better, it's just more to my own, personal liking) and also deals with formatting the generated code (using [PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)).

The best place to start learning how to use Stubless is the [Templates wiki page](https://github.com/shomisha/stubless/wiki/Templates) where you can learn about the general ideas behind the package and how to generate class definitions. You should also take a look at the [Blocks wiki page](https://github.com/shomisha/stubless/wiki/Blocks). After that, you can check out the reference docs (basically all other wiki pages), but I would recommend diving in and learning by doing :)