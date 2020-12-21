# Reference

This document provides a high-level description of all available Templates, as well as links to their respective reference pages where you can read about all of the available methods they each expose.

To gain an in-depth inside into the Templates, Blocks and supporting classes and the methods they provide please refer to dedicated reference pages for more details.

# Template reference

All of the Template classes are located in the `Shomisha\Stubless\DeclarativeCode` namespace.

Template|Description|Reference
---|---|---
`ClassTemplate`|This Template is the core of Stubless. It is used for generating classes.|[Reference](https://github.com/shomisha/stubless/wiki/ClassTemplate-Reference)
`ClassConstant`|This Template is used for representing class constants, their access modifiers and values.|[Reference](https://github.com/shomisha/stubless/wiki/ClassConstant-Reference)
`ClassProperty`|This Template is used for representing class properties, their access modifiers, types and default values.|[Reference](https://github.com/shomisha/stubless/wiki/ClassProperty-Reference)
`ClassMethod`|This Template is used for representing class methods, their access modifiers, whether they are abstract or final, arguments and return types.|[Reference](https://github.com/shomisha/stubless/wiki/ClassMethod-Reference)
`Argument`|This Template is used for representing method arguments, their types and default values.|[Reference](https://github.com/shomisha/stubless/wiki/Argument-Reference)
`Constant`|This Template is used for representing root constants and their values.|[Reference](https://github.com/shomisha/stubless/wiki/Constant-Reference)


# Imperative code reference

All of the Block classes are located in the `Shomisha\Stubless\ImperativeCode` namespace.

Block|Description|Reference
---|---|---
`Block`|This class is used for generating code blocks with multiple lines of code. It is the core of the declarative code part of Stubless, and also the class used fore specifying class method/function bodies.|[Reference](https://github.com/shomisha/stubless/wiki/Block-Reference)
`AssignBlock`|This class is used for generating PHP code that assigns a value to a variable or a class or object property.|[Reference](https://github.com/shomisha/stubless/wiki/AssignBlock-Reference)
`InstantiateBlock`|This class is used for generating PHP code that contains instantiating a class.|[Reference](https://github.com/shomisha/stubless/wiki/InstantiateBlock-Reference)
`InvokeFunctionBlock`|This class is used for generating PHP code that contains a function invocation.|[Reference](https://github.com/shomisha/stubless/wiki/InvokeFunction-Reference)
`InvokeMethodBlock`|This class is used for generating PHP code that contains an object method invocation.|[Reference](https://github.com/shomisha/stubless/wiki/InvokeMethodBlock-Reference)
`InvokeStaticMethodBlock`|This class is used for generating PHP code that contains a class static method invocation.|[Reference](https://github.com/shomisha/stubless/wiki/InvokeStaticMethodBlock-Reference)
`ReturnBlock`|This class is used for generating PHP code that is used to return a value from a function/method.|[Reference](https://github.com/shomisha/stubless/wiki/ReturnBlock-Reference)

## Control block reference

All of the control block classes are located in the `Shomisha\Stubless\ImperativeCode\ControlBlocks` namespace.

Block|Description|Reference
---|---|---
`IfBlock`|This class is used for generating PHP code that contains an if/elseif/else statement.|[Reference](https://github.com/shomisha/stubless/wiki/IfBlock-Reference)
`WhileBlock`|This class is used for generating PHP code that contains a while loop.|[Reference](https://github.com/shomisha/stubless/wiki/WhileBlock-Reference)
`DoWhileBlock`|This class is used for generating PHP code that contains a do-while loop.|[Reference](https://github.com/shomisha/stubless/wiki/DoWhileBlock-Reference)
`ForeachBlock`|This class is used for generating PHP code that contains a foreach loop.|[Reference](https://github.com/shomisha/stubless/wiki/ForeachBlock-Reference)



# `Shomisha\Stubless\References\Reference` reference

Class|Description|Reference
---|---|---
`Reference`|This class is an abstraction used for classes that generate PHP code that contains a variable/class/property reference.|[Reference](https://github.com/shomisha/stubless/wiki/Reference-Reference)
`Variable`|This class is used for generating PHP code that contains a variable reference.|[Reference](https://github.com/shomisha/stubless/wiki/Variable-Reference)
`This`|This class is used for generating PHP code that contains the `$this` reserved variable.|[Reference](https://github.com/shomisha/stubless/wiki/This-Reference)
`ArrayKeyReference`|This class is used for generating PHP code that contains a reference to an array key (`$array['key']`).|[Reference](https://github.com/shomisha/stubless/wiki/ArrayKeyReference-Reference)
`ObjectProperty`|This class is used for generating PHP code that contains an object property reference.|[Reference](https://github.com/shomisha/stubless/wiki/ObjectProperty-Reference)
`StaticProperty`|This class is used for generating PHP code that contains an class's static property reference.|[Reference](https://github.com/shomisha/stubless/wiki/StaticProperty-Reference)
`ClassReference`|This class is used for generating PHP code that contains a class references (`ClassName::class`)|[Reference](https://github.com/shomisha/stubless/wiki/ClassReference-Reference)
`StaticReference`|This class is used for generating PHP code that contains the `static` keyword.|[Reference](https://github.com/shomisha/stubless/wiki/StaticReference-Reference)
`SelfReference`|This class is used for generating PHP code that contains the `self` keyword.|[Reference](https://github.com/shomisha/stubless/wiki/SelfReference-Reference)

# Comparison reference

All of the `Comparison` classes are located in the `Shomisha\Stubless\Comparisons` namespace.

Class|Description|Reference
---|---|---
`Comparison`|This class is an abstraction used for classes that generate PHP code that compare two or more values.|[Reference](https://github.com/shomisha/stubless/wiki/Comparison-Reference)

# Value reference

All of the `Value` classes are located in the `Shomisha\Stubless\Values` namespace.

Class|Description|Reference
---|---|---
`AssignableValue`|This class is an abstraction for all PHP code elements that can serve as assignable or returnable values.|[Reference](https://github.com/shomisha/stubless/wiki/AssignableValue-Reference)
`Value`|This class is an abstraction used for classes that generate primary PHP values (integers, floats, strings, booleans and arrays).|[Reference](https://github.com/shomisha/stubless/wiki/Value-Reference)