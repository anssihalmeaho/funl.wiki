# Functions / Procedures
Functions and procedures are first class values in FunL. Functions and procedures consist of:

* body : expression which is evaluated when func/proc is called and result value is return value
* namespace (func/proc forms namespace of its own), consisting of
    * imports
    * let-definitions 
* arguments (symbols are assigned to namespace)
* scope (namespace hierarchy which is assigned to func/proc value at runtime)

Function/procedure values are always closures as value contains its surrounding scope (referencing environment).

Syntax of function:

    func(<argument> <argument> ...)
      <import-definition / let-definition>
      <import-definition / let-definition>
      ...

      <function body : expression>
    end

Procedure is syntactically similar to function but _func_ keyword is replaced with _proc_.

Syntax of procedure:

    proc(<argument> <argument> ...)
      <import-definition / let-definition>
      <import-definition / let-definition>
      ...

      <procedure body : expression>
    end

Example of function:

    my-function = func(p1 p2)
      import mymodule
      ret-value = call(mymodule.some-function p1 p2)
      
      sprintf('result = %s' str(ret-value))  # this is function body
    end
    
    call(my-function 'first arg' 'second arg')  # call function

Example of procedure:

    my-procedure = proc(p1 p2)
      import mymodule
      ret-value = call(mymodule.some-function p1 p2)
      
      import stdio
      _ = call(stdio.printf 'this can be done only from procedure: %v\n' ret-value)
      
      sprintf('result = %s' str(ret-value))  # this is function body
    end
    
    call(my-procedure 'first arg' 'second arg')  # call procedure

Example of subfunction usage:

    my-function = func(p1 p2)
      my-sub-function = func(p)
        plus(p1 p p2)
      end

      call(my-sub-function ', ')
    end
    
    call(my-function 'first arg' 'second arg')  # call function

Example of anonymous function value usage:

    import stdfu
    call(stdfu.filter list(1 2 3 4 5 6) func(v) eq(mod(v 2) 0) end)  # filter odd numbers away from list
    
    -> list(2, 4, 6)

Example of closure:

    get-extra-adder = func(extra-add)
      func(p1 p2)
        plus(p1 p2 extra-add)
      end
    end

    ten-adder = call(get-extra-adder 10)  # ten-adder holds its scope
    call(ten-adder 2 3)
    
    -> 15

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

