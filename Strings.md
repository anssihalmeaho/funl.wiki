# String values
String values are represented inside single quotes ('), for example:

    'this is text string'

## Escape characters
With backslash character (\) next character can be escaped, for example:

    'here\'s string: \'this is string\''
    evaluates -> 'here's string: 'this is string''

    'here is backslash inside the string: \\\ '
    evaluates -> 'here is backslash inside the string: \ '

There are following special escape values available:

Escape value | Description
------------ | -----------
\n           | newline
\a           | alert or bell
\t           | horizontal tab
\f           | form feed
\r           | carriage return
\v           | vertical tab

