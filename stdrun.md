# stdrun
Provides services for accessing FunL runtime environment (interpreter).

## Procedures

### add-to-mod-cache
Adds map as module to module cache in interpreter.

First argument defines symbol name for module (given as string).

Second argument is map from which key-value pairs are used for creating module
so that key (string) is to be symbol name in module and value is value for that symbol.

Return value is always **true**.


