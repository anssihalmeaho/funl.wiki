# stdrun
Provides services for accessing FunL runtime environment (interpreter).

## Procedures

### add-to-mod-cache
Adds map as module to module cache in interpreter.

First argument defines symbol name for module (given as string).

Second argument is map from which key-value pairs are used for creating module
so that key (string) is to be symbol name in module and value is value for that symbol.

Return value is always **true**.

Format:

```
call(stdrun.add-to-mod-cache <module-name:string> <map>) -> true
```

Example of usage:

```
ns main

do-something= proc()
	import mymodule

	_ = call(mymodule.say-hello 'Bob')
	_ = call(mymodule.say-bye 'Bob')
	'none'
end

main = proc()
	import stdrun

	mymod = map(
		'say-hello' proc(person) print('Hello ' person ' !') end
		'say-bye'   proc(person) print('Bye Bye ' person) end
	)
	_ = call(stdrun.add-to-mod-cache 'mymodule' mymod)
	call(do-something)
end

endns
```

Output is:

```
Hello Bob !
Bye Bye Bob
'none'
```

### backtrace
Returns current function/procedure call chain as list.
No arguments are given.

Each item in list is map which consists of:

* 'file': source file name (string)
* 'line': line number where func/proc definition starts (int)
* 'args': list of arguments (list)

Format:

```
call(stdrun.backtrace) -> list (of maps)
```

### run-sub
Runs new sub-interpreter for given source file name (1st argument).
Optionally argument list can be given to started **main** (optional 2nd argument).

Format:

```
call(stdrun.run-sub <source-file:string> <optional:args:list>) -> list(ok:bool error:string return-value)
```

Return value is list:

1. **true** if success, **false** if failed
2. error description if failed
3. return value 

### run-sub-package
Runs new sub-interpreter for given package (package file name given as 1st argument).
Optionally argument list can be given to started **main** (optional 2nd argument).

```
call(stdrun.run-sub-package <package-file-name:string> <optional:args:list>) -> list(ok:bool error:string return-value)
```

Return value is list:

1. **true** if success, **false** if failed
2. error description if failed
3. return value 

### run-sub-pack-raw
Runs new sub-interpreter for given package **data** (tar format).
First argument is name which is used as "file name", raw package data (as opaque byte-array) is given as 2nd argument.
Optionally argument list can be given to started **main** (optional 3rd argument).

```
call(stdrun.run-sub-pack-raw <file-name:string> <raw-data:opaque-byte-array> <optional:args:list>) -> list(ok:bool error:string return-value)
```

Return value is list:

1. **true** if success, **false** if failed
2. error description if failed
3. return value 

