# Namespaces
Namespace defines scope in which symbols are visible. Namespaces can be on "global" level (module level) and also in function/procedure level by default (as each function/procedure forms namespace of its own).
Global level namespace is defined like:

    ns <symbol>
    
    <import-definition / let-definition / oper-call-expression>
    <import-definition / let-definition / oper-call-expression>
    ...
    
    endns

Example:

    ns mymodule
    
    import othermodule
    myvalue = othermodule.othervalue
    
    endns

Expressions which are operator calls are allowed in global level of module.

# Import definitions
Import brings other module/namespace visible to current namespace.
Import definition can appear in:
* Global level
* In function/procedure scope (in which case its visibility is limited to that function/procedure)

Imports can be defined like:

    import <symbol>
    import <string> as <symbol>

With **as** keyword import specifier string can be given. For now there's
possibility to define file extension to be something else than ".fnl":

    import 'file:mymod.txt' as mymod

Symbols of imported namespace are accessed by using dot-notation:

    <module-name>.<symbol>

FunL includes some standard libraries which can be imported (those are built-in to
FunL interpreter), for example:

    import stdfu
    import stdtime

# Let definition
Let definition evaluates expression and assigns result value to symbol in current scope.

    <symbol> = <expression>

No other let definition with same symbol can exist in same scope.

# Symbol
Symbol consists of alphanumeric characters and in addition "_" and "-" characters.
Symbols are given in:
1. let definitions (_my-num = 10_, where my-num is symbol)
2. function/procedure arguments (_func(p1 p2) list(p1 p2) end_, where p1 and p2 are symbols)

Symbol in some imported namespace can be referenced via import path.
Import path has one or more module names separated with dot and actual symbol name as last. 
Example:

    import somemodule
    a = somemodule.some-name
    b = somemodule.someothermodule.some-symbol

# Expression
Expression can be:
* Symbol
* Value
* Operator call

Expression can be evaluated and result is value.
Evaluation is done like this:

Expression | Evaluation method
---------- | -----------------
Symbol | Reading value for symbol from related scope
Value | No need for evaluation, value itself is result
Operator call | Operator call is executed and resulting value is result

# Values
There are following types of values:

Type | Description
---- | -----------
int | integer values, for example 10
float | floating point value, for example 10.0 or 0.5
bool | boolean value, possible value: true, false
string | for example 'this is string'
function | function value, for example func(x) plus(x 10) end
procedure | procedure value, for example proc(x) plus(x 10) end
map | immutable associative key value collection
list | immutable sequential list collection
channel | channel value
external procedure | procedure or function implemented with Go
opaque value | transparent value which implementation is visible in external procedure
thunk value | on-demand evaluated expression (and related scope), caches evaluated value

## Arithmetic types: int / float
[Arithmetic values](https://github.com/anssihalmeaho/funl/wiki/Aritchmetic-types)

## Strings
[String values](https://github.com/anssihalmeaho/funl/wiki/Strings)

## Lists
[List values](https://github.com/anssihalmeaho/funl/wiki/List)

## Maps
[Map values](https://github.com/anssihalmeaho/funl/wiki/Map)

## Functions and Procedures
[Function and Procedure values](https://github.com/anssihalmeaho/funl/wiki/Functions-and--Procedures)

## Opaque values
[Opaque Type](https://github.com/anssihalmeaho/funl/wiki/Opaque-Value)

## Thunk values
[Thunk Type](https://github.com/anssihalmeaho/funl/wiki/Thunk-Value)

# Operators
Operator call takes zero or more arguments (expressions). Argument expressions
may or may not be evaluated by operator.

    <operator>(<expression> <expression> ...)
    <operator>()

Examples of operator calls:

    plus(1 2 3)
    plus(1 plus(2 3))
    call(func() 'whatever' end)
    chan()

There are following operators: 

operator | description
-------- | -----------
add | Adds value(s) in the front of the list
and | Performs logical and -operation for arguments
append | Appends value(s) to the end of the list
argslist | Returns list of arguments given to current func/proc call
call | Calls function or procedure
case | Matches value and returns corresponding value
chan | Creates channel
cond | Multiway conditional expression (multiway if)
conv | Type conversion
defer | Creates thunk value from given expression
del | Deletes value from map (new map returned)
dell | Similar to del (check help for details)
div | Arithmetic division
empty | Tells whether list/map is empty
eq | Compares values (true if same)
error | Generates runtime error
eval | Evaluates expressions (given as string) to value
extend | Concatenates several lists to one
find | Finds item in list or string
float | Constructs float value
force | Forces evaluation of thunk value
ge | Greater than or equal comparison
get | Gets value for given key from map
getl | Similar to get (check help for details)
gt | Greater than comparison
head | Gets head of list
help | Provides language help
if | Conditional evaluation
imp | Imports module as map
in | Returns if item is in list/map/string
ind | Get item in list/string located in certain index
keys | All keys of map as list
keyvals | All key-value pairs of map as list
last | Last item in list
le | Less than or equal comparison
len | Length of list/map/string
let | Let-definition by using operator
list | Creates list
lt | Less than  comparison
map | Creates map
minus | Arithmetic subtraction
mod | Modulo operation
mul | Arithmetic multiplication
name | String representation of symbol given as argument
not | Logical not
or | Logical or
plus | Arithmetic sum or strings concatenation
print | Prints to screen/stdout (debug purpose)
put | Puts key-value pair to map
recv | Receives value from channel
recwith | Receives value from channel with options-map
rest | Rest of the list (excluding head)
return | Returns from function/procedure call with given value
reverse | List in reverse order
rrest | List without its last item
select | Receives input value from any of several channels
send | Sends value to channel
slice | "slice" (sub-list/sub-string) of list/string 
spawn | Starts fiber
split | List of substrings splitted by separator string
sprintf | Formatting to string
str | String representation of value
symval | Returns value represented by symbol name
try | Catches runtime error
tryl | Catches runtime error, returns list (ok, error, value)
type | Returns type of value
vals | All values of map as list
while | Similar to call -operator used for tail call optimization

Here is more description about how operators are used:

[operators explained](https://github.com/anssihalmeaho/funl/wiki/Operators-explained)

# Syntax specialities
## List expansion
List can be expanded to separate items by using expander ":" character. 
It can be used in:
1. Let definition
2. operator operand

Examples:

    l = list(1 2 3)
    plus(l:) # is same as plus(1 2 3)
    plus(list(10 20): l:) # is same as plus(10 20 1 2 3)

    x y z = list(1 2 3):   # sets x -> 1, y -> 2, z -> 3 
    x _ _ = list(1 2 3):   # sets x -> 1, items 2 and 3 are ignored

## Separators: whitespace vs. comma
Separation of items is needed in:
* argument listing in function/procedure
* calling operator and separating arguments from each other

FunL accepts comma "," as separator as well as any whitespace character.
Examples:

    myfunc1 = func(a b)
      plus(a b)
    end
    
    myfunc2 = func(a, b)
      plus(a, b)
    end

    l = list(1, 2, 3)
    l = list(1 2 3)

    call(myfunc1 'hello' ' world')
    call(myfunc2, 'hello', ' world', )
    call(myfunc2, 'hello', ' world')

## Blank symbol
Sometimes returned value for example from operator call doesn't matter
and value can be received to **blank symbol** which is underscore character ("_").
Also if some argument in function/procedure is not needed then it can be received
to blank symbol.
Examples:

    x y _ = list(1 2 3):
    _ _ v = argslist():
    _ = print('v has value ' v)
    myfunc = func(a _ c) plus(a c) end

## Operator call expressions in namespace

There can be several expressions in global namespace or in function/procedure namespace.
In func/proc only **last expression** is function body (it's evaluated to return value), 
other expressions are interpreted as let-definitions to **blank symbol** (_).

This is mostly useful in procedures where writing let definitions with
blank symbol (_) can be avoided by just writing the (operator call) expression.
Other usage is when adding some **print** -operator calls to code (also in functions).

These "other expressions" need to be operator calls (not values or symbols).
Parser transforms those expressions to let-expressions for **blank symbol** (_).

# Comments
There are two ways for commenting in code:
* line comments
* multiline comments

```
# this is line comment
/* this is
   multiline
   comment */
```
