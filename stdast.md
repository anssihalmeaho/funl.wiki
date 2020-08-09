
# stdast
Provides tools for processing FunL code AST (Abstract Syntax Tree) as FunL values.
There are services for parsing textual content (string) to AST format:

* parse-ns-to-ast
* parse-expr-to-ast

There are services for turning AST into FunL runtime structures:

* eval-ast
* p-eval-ast
* import-ast

There is service for turning function/procedure value into AST format:

* func-value-to-ast


## AST structure

AST returned from parse-ns-to-ast is module map.
Module presented in AST is map with following key-values:

Key | Value
--- | -----
'nspace' | map : namespace
'name' | string, module name

Namespace map has following key-values: 

Key | Value
--- | -----
'syms' | list of let-definitions
'imports' | map of module imports

Let-definition is presented as list of two items:

1. Symbol name (string)
2. Expression-map

Map of module imports has:

* keys: module names (string)
* values: empty string '' (or in case of import with *as* definition contains import string)

Expression-map has different formats depending if it has some of following keys:

* 'val' => it's value (bool/int/float/string), value is directly value in map
* 'sym' => it's symbol
* 'op' => it's operator call
* 'func' => it's function/procedure definition

All expression-maps have common part:

Key | Value
--- | -----
'expand' | bool -> true if expression has list expansion
'expand-idx' | list -> index values (int) in which operator arguments are expanded

Symbol expression is presented as list of strings so that symbol path
parts are items in list. For example:
somemod.x -> list('somemod', 'x')
x -> list('x')

Operator call expression is presented as list where:

1. First item is operator name (string)
2. Following items are expression-maps of operator call arguments

Function/procedure definition is presented as map with following key-values:

Key | Value
--- | -----
'body' | expression-map for body
'ns' | map : namespace
'args' | list of arguments names (string)
'is-proc' | true if procedure, false if function
'line' | int : source code line where func/proc definition starts
'pos' | int : position in which definition starts is source code file
'file' | string : source file name


## Functions and procedures

### parse-ns-to-ast
Parses content of input string to AST and returns it. 
Assumes that input string defines module (namespace).

type: function

Format:

    call(stdast.parse-ns-to-ast <string:input>) -> <list: is-ok error-description ast-map>

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded
3. module in AST format (map), empty map in case of failure

### parse-expr-to-ast
Parses content of input string to AST and returns it.
Assumes that input string defines expression.

type: function

Format:

    call(stdast.parse-expr-to-ast <string:input>) -> <list: is-ok error-description ast>

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded
3. expression in AST format

### func-value-to-ast
Returns AST of function/procedure value given as argument.

type: function

Format:

    call(stdast.func-value-to-ast <func/proc-value>) -> <list: is-ok error-description ast-map>

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded
3. func/proc in AST format (map), empty map in case of failure

### eval-ast
Evaluates AST given as argument and returns resulting value.

type: function

Format:

    call(stdast.eval-ast <ast>) -> <list: is-ok error-description value>

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded
3. value to which AST is evaluated

### p-eval-ast
Same as **eval-ast** but is procedure (allows procedure calls during evaluation).

type: procedure

### import-ast
Assumes AST given as argument to be module/namespace AST.
Adds module defined by AST to import cache.

type: procedure

Format:

    call(stdast.import-ast <ast>) -> <list: is-ok error-description>

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded

## Examples
Some examples.

### Using parse-ns-to-ast and import-ast
Defining module as string and adding it to import cache and using it after that:

```
demo-ns = proc()
	import stdast

	module-content = 'ns ownmod import stdio say-hello = proc(p) call(stdio.printline \'Hello \' p) end endns'
	_ _ ast = call(stdast.parse-ns-to-ast module-content):
	res = call(stdast.import-ast ast)

	f = proc()
		import ownmod
		call(ownmod.say-hello 'Bob')
	end

	call(f)
end

call(demo-ns)

-> 
Hello Bob
true

```

### Using func-value-to-ast and p-eval-ast
Transforming procedure to AST. Then transforming AST to JSON. And transforming
JSON to bytearray. And back: bytearray -> JSON -> AST -> procedure:

```
	import stdjson
	import stdast

	f = proc(p1 p2 p3)
		import stdfu
		import stdio
		_ = call(stdio.printline 'arguments: ' argslist())

		l = list(p1 p2 p3)
		call(stdfu.filter l func(x) eq(type(x) 'int') end)
	end

	_ _ ast = call(stdast.func-value-to-ast f):
	_ _ bytes = call(stdjson.encode ast):
	_ _ back-ast = call(stdjson.decode bytes):
	_ _ new-f = call(stdast.p-eval-ast back-ast):

	call(new-f 3 0.25 10)

->
arguments: list(3, 0.25, 10)
list(3, 10)

```

### Example of function AST

```
	import stdast

	expr = 'func(p1 p2) l1 = p1 l2 = p2 plus(l1 l2) end'
	_ _ ast = call(stdast.parse-expr-to-ast expr):
	ast

->

map('expand' : false, 'expand-idx' : list(), 'func' : map('body' : map('op' : list('plus', map('expand' : false, 'expand-idx' : list(), 'sym' : list('l1')), map('expand' : false, 'expand-idx' : list(), 'sym' : list('l2'))), 'expand-idx' : list(), 'expand' : false), 'ns' : map('syms' : list(list('l1', map('expand' : false, 'expand-idx' : list(), 'sym' : list('p1'))), list('l2', map('expand' : false, 'expand-idx' : list(), 'sym' : list('p2')))), 'imports' : map()), 'pos' : 5, 'is-proc' : false, 'line' : 1, 'args' : list('p1', 'p2'), 'file' : ''))

```

