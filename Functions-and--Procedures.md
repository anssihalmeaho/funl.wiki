# Functions / Procedures
Functions and procedures are first class values in FunL. Functions and procedures consist of:

* body : expression which is evaluated when func/proc is called and result value is return value
* namespace (func/proc forms namespace of its own), consisting of
    * imports
    * let-definitions 
* arguments (symbols are assigned to namespace)
* scope (namespace hierarchy which is assigned to func/proc value at runtime)

Function/procedure values are always closures as value contains its surrounding scope (referencing environment).

Example of function:

    my-function = func(p1 p2)
      import mymodule
      ret-value = call(mymodule.some-function p1 p2)
      
      sprintf('result = %s' str(ret-value))  # this is function body
    end
    
    call(my-function 'first arg' 'second arg')  # call function

TBD: example procedure/closure/sub-function
TBD: func/proc syntactical structure

## Difference between functions and procedures
Difference between functions and procedures is that functions are _referentially transparent_ (pure) while procedures may not be. There are several implications from that:

* functions are not allowed to call procedures (runtime error is generated in case)
* several operators are not allowed to be used in functions

So FunL divides code to pure functional part and to impure part which may have side-effects.

## call operator
Calling func/proc happens by applying call -operator for func/proc value
TBD: argslist usage

## while operator

## external functions/procedures



