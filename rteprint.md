# Runtime error printings for debugging

## Go level call stack backtrace printing

### FUNLGOBACKTRACE environment variable
If environment variable **FUNLGOBACKTRACE** is set (to any value) FunL interpreter
prints Go language level call stack backtrace in case Go level panic is catched at main
level (FunL runtime errors which are not catched with _try_ and Go level errors).

## Runtime error printout
With ```-rteprint``` option FunL interpreter prints runtime error
printout if runtime error occurs (even if it's catched with **try**).

### RTE printout structure
RTE printout prints current scope in which RTE happened.

**Note**. scope is not "call stack" so it doesn't show all
function/procedure calls but _lexical scope_ of location 
where RTE happened.

Scope is presented by activation records (frames) according
to static links of visibility so that first item is outermost
frame in lexical scope.

Each frame contains:

* **args**: arguments of function/procedure call
* **symbol values**: let-definitions in frame and call arguments mapped to symbols

### Example : basic case

```
ns main

bad-code = proc(p)
	v = 1
	mul(p v)
end

main = proc()
	call(bad-code 'something')
end

endns

->

call scope (RTE):
  1: File: , Line 0, Pos: 0
       args:

       symbol values:
       bad-code: func-value: file: cr1.fnl line: 3 pos: 16
       main: func-value: file: cr1.fnl line: 8 pos: 12
  2: File: cr1.fnl, Line 3, Pos: 16
       args:
       1. 'something'

       symbol values:
       p: 'something'
       v: 1
Runtime error:  Invalid type for mul
```

Here first item in call scope is main module namespace (or root procedure created by FunL runtime).
Second item in call scope is procedure call to _bad-code_ procedure.
It has 1st argument as value 'something' (see **args**).
It has symbols (see **symbol values**):

* argument p -> 'something'
* let-definition : v -> 1

Function/procedure is identified by File/Line/Pos defined in frame item, those define where
related function/procedure definition starts.

### Example of showing lexical scope

```
ns main

bad-code = proc(p)
	mul(p 1)
end

get-bad-proc = proc(v)
	proc()
		call(bad-code 'oops')
	end
end

main = proc()	
	bad-proc = call(get-bad-proc 'some value')
	call(bad-proc 'something')
end

endns

->

call scope (RTE):
  1: File: , Line 0, Pos: 0
       args:

       symbol values:
       main: func-value: file: cr2.fnl line: 13 pos: 12
       bad-code: func-value: file: cr2.fnl line: 3 pos: 16
       get-bad-proc: func-value: file: cr2.fnl line: 7 pos: 20
  2: File: cr2.fnl, Line 3, Pos: 16
       args:
       1. 'oops'

       symbol values:
       p: 'oops'
Runtime error:  Invalid type for mul
```

Here it can be seen that eventhough call stack is _main_ -> anonymous func returned from get-bad-proc -> _bad-code_
RTE printout shows scope seen from _bad-code_ (where runtime error happened).

### Example of RTE happening in module

```
ns main

main = proc()
	import modcrasher
	call(modcrasher.mod-crasher 'something')
end

endns

=== 

ns modcrasher

mod-value = 'this is some module level value'

mod-crasher = proc(p)
	v = mod-value
	error('crashing in module: ' p)
end

endns

->

call scope (RTE):
  1: -
  2: File: /example/modules/modcrasher.fnl, Line 6, Pos: 19
       args:
       1. 'something'

       symbol values:
       p: 'something'
       v: 'this is some module level value'
Runtime error:  crashing in module: something
```

Here RTE happens in procedure which is located in module.
Module top level namespace cannot be seen here (it's just marked with "-").
This could be developed further so that it would be shown.

