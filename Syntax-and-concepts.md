# Namespaces
Namespace defines scope in which symbols are visible. Namespaces can be on "global" level (module level) and also in function/procedure level by default (as each function/procedure forms namespace of its own).
Global level namespace is defined like:

    ns <symbol>
      <import-definition / let-definition>
      <import-definition / let-definition>
      ...
    endns

Example:

    ns mymodule
      import othermodule
      myvalue = othermodule.othervalue
    endns

# Import definitions
Import brings other module/namespace visible to current namespace.
Import definition can appear in:
* Global level
* In function/procedure scope (in which case its visibility is limited to that function/procedure)

Imports can be defined like:

    import <symbol>
    import <string> as <symbol>

...2nd one, TBD...

Symbols of imported namespace are accessed by using dot-notation:

    <module-name>.<symbol>

# Let definition
Let definition evaluates expression and assigns result value to symbol in current scope.

    <symbol> = <expression>

No other let definition with same symbol can exist in same scope.

# Symbol / Symbol Path
Symbol consists of alphanumeric characters and in addition "_" and "-" characters.
Symbol path is several symbols separated with dot.

# Expression
Expression can be:
* Symbol, Symbol Path
* Value
* Operator call

Expression can be evaluated and result is:
Expression | Evaluation method
---------- | -----------------
Symbol, Symbol Path | Reading value for symbol from related scope
Value | No need for evaluation, value itself is result
Operator call | Operator call is executed and resulting value is result

# Values
There are following types of values:
Value | Description
----- | -----------
int | integer values, for example 10
float | floating point value, for example 10.0 or 0.5
boolean | boolean value, possible value: true, false
string | for example 'this is string'
function | function value, for example func(x) plus(x 10) end
procedure | procedure value, for example proc(x) plus(x 10) end
map | immutable associative key value collection
list | immutable sequential list collection
chan | channel value
external procedure | procedure or function implmented with Go
opaque value | transparent value which implementation is visible in external procedure

# Operators
Operator call takes zero or more arguments (expressions). Argument expressions
may or may not be evaluated by operator.

    <operator>(<expression> <expression> ...)
    <operator>()

There are following operators: 

operator | description
-------- | -----------
add | Adds value(s) in the front of the list
and | Performs logical and -operation for arguments
append | Appends value(s) to the end of the list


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
