# String values
String values are represented inside single quotes ('), for example:

    'this is text string'

## Escape characters
With backslash character (\\) next character can be escaped, for example:

    'here\'s string: \'this is string\''
    evaluates -> 'here's string: 'this is string''

There are following special escape values available:

Escape value | Description
------------ | -----------
\n           | newline
\a           | alert or bell
\t           | horizontal tab
\f           | form feed
\r           | carriage return
\v           | vertical tab

Following operators are useful for string manipulation:

* sprintf : formatted strings
* plus : concatenation of strings
* len : length of string
* in : substring query
* str : converting other type of value to string
* split : split string into parts defined by separator string
* slice : define substring by giving index limits
* find : find substring in string
* ind : give character in location defined by index (character is string of length 1)

