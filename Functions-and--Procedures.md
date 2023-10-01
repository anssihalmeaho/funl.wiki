# Functions / Procedures
Functions and procedures are first class values in FunL. Functions and procedures consist of:

* body : expression which is evaluated when func/proc is called and result value is return value
* namespace (func/proc forms namespace of its own), consisting of
    * imports
    * let-definitions 
    * operator call expressions 
* arguments (symbols are assigned to namespace)
* scope (namespace hierarchy which is assigned to func/proc value at runtime)

Function and procedure can contain many expressions but only last expression is
interpreted as body. Other expressions are interpreted as let-definitions to **blank symbol** (_).
Other expressions can only be operator calls (not values or symbols).

Function/procedure values are always closures as value contains its surrounding scope (referencing environment).

Syntax of function:

    func(<argument> <argument> ...)
      <import-definition / let-definition / oper-call-expression>
      <import-definition / let-definition / oper-call-expression>
      ...

      <function body : expression>
    end

Procedure is syntactically similar to function but _func_ keyword is replaced with _proc_.

Syntax of procedure:

    proc(<argument> <argument> ...)
      <import-definition / let-definition / oper-call-expression>
      <import-definition / let-definition / oper-call-expression>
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
      call(stdio.printf 'this can be done only from procedure: %v\n' ret-value)
      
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
Calling func/proc is made by applying _call_ -operator for function/procedure value.

    call(<function/procedure> <argument-expression> <argument-expression> ...)

All arguments (expressions) are evaluated before entering function/procedure, so
function/procedure implementation sees arguments as (evaluated) values.
In function/procedure local namespace is populated with imports and let-defintions
and after that function/procedure body is evaluated and result of that is returned
as value.

### Using argslist() to access arguments
Arguments of function/procedure call can be accessed also by using _argslist_ -operator.
It returns argument values in list.

Example:

    my-function = func()  # could be also for example: my-function = func(a b c)
      argslist()
    end
    
    call(my-function 1 2 3)
    -> list(1, 2, 3)


Variadic functions/procedures (variable number of arguments) can be implemented 
with _argslist_, example of middle procedure which prints argument list and
forwards arguments to function:

    my-function = func(a b c)
	    list(a b c)
    end
    
    my-middle-procedure = proc()
      args = argslist()
      import stdio
      _ = call(stdio.printline 'middle procedure: args: ' args)
      
      call(my-function args:)
    end
    
    call(my-middle-procedure 1 2 3)
    -> middle procedure: args: list(1, 2, 3)
       list(1, 2, 3)

## while operator
Recursive function/procedure calls has no limits for stack usage and usually
in functional languages this is solved usually by using "tail call recursion".
In FunL this effect of "tail call recursion" is achieved by using _while_ -operator.
Using _while_ is much like function/procedure calling itself with _call_ -operator,
difference is that in _while_ current call frame arguments are overwritten with
new values from _while_ arguments and let-definitions are re-evaluated to new
values.

**Note**. _while_ can only be used in function/procedure body (not in let-definition
or in operator call argument)

Usage of _while_:

    func/proc(<arg-1> <arg-2>)
      import <module>  # imports remain same
      <symbol> = <expression>  # symbol value is re-evaluated

      while( <condition>  # as long as condition is true current frame re-evaluated
        <new-arg-1>  # new value for argument
        <new-arg-2>  # new value for argument
        <result-value>  # result value to be returned from function
      )
    end

Iterating over sequence of data would be one use case for _while_ usage.

Example:

    calc-sum = func(num-list)
      looper = func(nums result-sum)
        while( not(empty(nums))
          rest(nums)                   # next value -> nums
          plus(head(nums) result-sum)  # next value -> result-sum
          result-sum                   # this is returned
        )
      end
      
      call(looper num-list 0)
    end
    
    call(calc-sum list(10 25 100 75))
    -> 210

Another usage for _while_ could be in case some fiber or procedure is receiving inputs
in asynchronous event loop (for example from channel) endlessly.

Example: fiber is spawned to produce numbers to channel after every one second,
main procedure remains reading from channel endlessly:

    receiver = proc(ch)
      import stdio
      call(proc()
        msg = recv(ch)
        _ = call(stdio.printf 'received: %d\n' msg)
        while(true 'never gets this')
      end)
    end
    
    ticker = proc(ch)
      import stdtime
    
      wait-and-send = proc(count)
        _ = call(stdtime.sleep 1)  # sleeps 1 second
        _ = send(ch count)
        while(true plus(count 1) 'never gets this')
      end
    
      call(wait-and-send 0)
    end
    
    ch = chan()
    reader-fiber = spawn(call(ticker ch))
    call(receiver ch)
    ->
    received: 0
    received: 1
    received: 2
    ...

**Note.** There are **stdfu.loop** function and **stdfu.ploop** procedure in [stdfu](https://github.com/anssihalmeaho/funl/wiki/stdfu) to wrap _while_ -operator to more compact form in some cases.

## External functions/procedures
External functions/procedures are functions or procedures implemented with Go.
Those may be used for performance reasons and to extend FunL code to use
some external services.
Syntactically external function/procedure usage does not differ from
using functions/procedures written in FunL, _call_ -operator is applied
in similar way.
External procedure values contains:

* Go function which implements external procedure/function
* boolean field which tells if it's function or procedure

External procedure can not be called from FunL function. External
function can be called from FunL function or procedure.

From Go external function/procedure implementation is like:

```go
type ExtProcType struct {
	Impl       func(*Frame, []Value) Value
	IsFunction bool
}
```

**Note** FunL runtime has no control for verifying external function purity
so with external function implementation need to be careful about not having
side-effects.


