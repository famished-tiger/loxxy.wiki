__Lox__ is a simple language defined in Bob Nystrom's online book [Crafting Interpreters](https://craftinginterpreters.com/ ).  
In this first-class book, the author presents the language, then explains step-by-step the implementation of:
* a tree-walking interpreter in Java; then,
* an interpreter written in C based on a virtual machine.

Although fairly simple, __Lox__ is far from being a toy language:
- Dynamically typed,
- Provides data types such as booleans, numbers and strings,
- Supports arithmetic operations (+, -, *, / ) and comparison ( >, >= , <, <=)
- Implements equality operators (==, !=) and the logical connectors `and` and `or`.
- Control flow statements `if`, `for` and `while`
- Functions and closures
- Object-orientation (classes, methods, inheritance).

For a nice intro about the language, jump to [chapter 3](https://craftinginterpreters.com/the-lox-language.html).

The book contents and its source code are accessible in the [craftinginterpreters](https://github.com/munificent/craftinginterpreters) repository in Github.