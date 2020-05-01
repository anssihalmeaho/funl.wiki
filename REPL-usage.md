
# Using REPL
FunL REPL is interactive shell which reads user inputs, evaluates those, prints result and continues this until user wants to quit.

REPL is started with **-repl** option:

    ./funla -repl
    
    Welcome to FunL REPL (interactive command shell)
    funl> 

Evaluating expressions:

    funl> plus(1 2 3)
    6
    funl>

There's help:

    funl> help
    Input can be:
      help         -> prints this help
      ?            -> prints this help
      quit         -> exits repl
      exit         -> exits repl
      <expression> -> evaluates expression and prints result
    
    Adding < to end of line causes repl to gather more input before evaluation
    
    funl>


