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
Symbol/, Symbol Path | Reading value for symbol from related scope
Value | No need for evaluation, value itself is result
Operator call | Operator call is executed and resulting value is result

