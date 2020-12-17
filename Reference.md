# Reference

This document provides a high-level description of all available Templates, as well as links to their respective reference pages where you can read about all of the available methods they each expose.

To gain an in-depth inside into the Templates, Blocks and supporting classes and the methods they provide. Please refer to dedicated reference pages for more details.

# Template reference

All of the Template classes are stored in the `Shomisha\Stubless\DeclarativeCode` namespace.

Template|Description|Reference
---|---|---
`ClassTemplate`|This Template is the core of Stubless. It is used for generating classes.|[Reference](https://github.com/shomisha/stubless/wiki/ClassTemplate-Reference)
`ClassConstant`|This Template is used for representing class constants, their access modifiers and values.|[Reference](https://github.com/shomisha/stubless/wiki/ClassConstant-Reference)
`ClassProperty`|This Template is used for representing class properties, their access modifiers, types and default values.|[Reference](https://github.com/shomisha/stubless/wiki/ClassProperty-Reference)
`ClassMethod`|This Template is used for representing class methods, their access modifiers, whether they are abstract or final, arguments and return types.|[Reference](https://github.com/shomisha/stubless/wiki/ClassMethod-Reference)
`Argument`|This Template is used for representing method arguments, their types and default values.|[Reference](https://github.com/shomisha/stubless/wiki/Argument-Reference)
`Constant`|This Template is used for representing root constants and their values.|[Reference](https://github.com/shomisha/stubless/wiki/Constant-Reference)


# Block reference

All of the Block classes are stored in the `Shomisha\Stubless\ImperativeCode` namespace.

Block|Description|Reference
---|---|---
`Block`|This Block is used for presenting code blocks with multiple lines of code. It is the core of the declarative code part of Stubless, and also the class used fore specifying class method/function bodies.|[Reference](https://github.com/shomisha/stubless/wiki/Block-Reference)