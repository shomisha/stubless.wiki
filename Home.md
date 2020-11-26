# Stubless

Stubless is a package for generating PHP source code using a readable, fluent, object-oriented API, and without the usage of any stubs. 
It is ideal for generator commands and takes away the need for manipulating strings when programmatically generating PHP code.

It works with Template classes. The PHP code Stubless generates is broken down into pieces of source code, and all of the pieces are represented using Template classes. All of the templates can be printed into a regular string inside a PHP script, or can be saved to a file on the disk. 

Stubless is designed to mainly support generating PHP classes, and in general it was designed to support generating object-oriented PHP. At the time of writing, it is really good at declarative object-oriented code and does not support creating any imperative code. However, this is likely to change in the near future, as I intend to support imperative programming soon.

The package heavily relies on the [nikic/php-parser](https://github.com/nikic/php-parser) library. This library provides mechanisms for generating PHP code, and Stubless is basically a wrapper around it that provides a fluent API (I can't say the API is better, it's just more to my own, personal liking) and also deals with formatting the generated code (using [PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)).

The best place to start learning how to use Stubless is the [Abstraction wiki page](https://github.com/shomisha/stubless/wiki/Abstraction) where you can learn about the general ideas behind the package. After that, you can check out the reference docs (basically all other wiki pages), but I would recommend diving in and learning by doing :)