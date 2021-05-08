## Compatibility
`Loxxy` passes the [test suite](https://github.com/munificent/craftinginterpreters/tree/master/test) of the reference implementation.  
The only notable difference are the text of some error messages (_from the scanner and parser parts_).  

## Enhancements
Although the intent was to implement a language that stood very close to "standard" __Lox__, a few minor improvements have been incorporated here.  
   * [Block comments](#block-comments)
   * [Escape sequences in strings](#escape-sequence-in-strings)

### Block comments
Standard Lox supports line comments only.
```
// A line comment
print "Hello, world!";
```

Loxxy also supports block comments `/* ... */` 
```
/******************
 * A block comment
******************/
print "Hello, world!";
```
Block comments can be nested.

### Escape sequences in strings
In __Lox__, a string literal is any sequence of characters enclosed between two double quotes. Period.  
Pretty simple, no?...
```
  var str = "Hello";
  print str; // => Hello
```

Question: how do you put a double quote character inside a string literal?
In standard __Lox__, you cannot... 
To alleviate this limitation, `Loxxy` supports escape sequences within string literals.
```
  print "This string contains \"quotes\""; // => This string contains "quotes"
```





