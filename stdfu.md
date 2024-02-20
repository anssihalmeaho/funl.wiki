
# stdfu
Support for creating functional compositions with higher order functions.

## Functions

### filter
Chooses from list or map items for which function given as 2nd
argument returns true and result list/map is returned.

type: function

Arguments are:

1. data which is filtered (list or map)
2. function which selects items

For list selection function is type of:

    func(<item>) -> bool (if true key-value is selected)

For map selection function is type of:

    func(<key> <value>) -> bool (if true key-value is selected)

Format:

    call(stdfu.filter <list/map> <func>) -> <list/map>

Example: filtering list

```
data = list(1 2 'hello' list() 'world' 0.5)
# choose string type of items
call(stdfu.filter data func(item) eq(type(item) 'string') end)

-> list('hello', 'world')
```

Example: filtering map

```
data = map(1 2 20 20 'a' 'b' 10 10)
# choose key-value pairs in which key is same as value
call(stdfu.filter data func(key value) eq(key value) end)

-> map(20 : 20, 10 : 10)
```


### foreach
Goes through all items in list (1st argument) and calls function (given as 2nd argument)
to which item and cumulative value is given as arguments, function returns next cumulative
value. Return value is cumulative value after all items are iterated.
Initial cumulative value is given as 3rd argument.

type: function

Arguments are:

1. list which is iterated through
2. function to calculate cumulative value
3. initial cumulative value

Format of function to calculate cumulative value:

    func(<item> <previous-cumulative-value>) -> <next-cumulative-value>

Format:

    call(stdfu.foreach <list> <func> <init-cumulative-value>) -> <value>

Example: Counting sum of all integers in list:

```
data = list(1 3 10 5 1)
# counting sum of integers in list
call(stdfu.foreach data func(item cumulative) plus(item cumulative) end 0)

-> 20
```

### generate
Generates list of values in integer range (start = 1st argument, end = 2nd argument)
by calling function (given as 3rd argument) with each integer value in range,
returned value of function is assigned to list to corresponding index.

type: function

Arguments are:

1. range start value (int)
2. range end value (int)
3. function to generate new item based on integer value

Format of function (3rd argument):

    func(<int-value>) -> <value>

Format:

    call(stdfu.generate <start-int> <end-int> <func>) -> <list>

Example: Generating list in range [5, 10] -> multiply index value with 2:

```
call(stdfu.generate 5 10 func(item) mul(2 item) end)

-> list(10, 12, 14, 16, 18, 20)
```

### apply
Maps list of items to new list by applying function (given as 2nd argument) to
each item in list. Return value is new list.

type: function

Arguments are:

1. list of items for which function is applied
2. function which is applied

Format of function (2nd argument):

    func(<value>) -> <value>

Format:

    call(stdfu.apply <list> <func>) -> <list>

```
data = list(1 3 10 5 1)
# making new list in which each item is summed with value 100
call(stdfu.apply data func(item) plus(item 100) end)

-> list(101, 103, 110, 105, 101)
```
### proc-apply
Similar to **stdfu.apply** but allows handler to be procedure (or function). 

type: function

Format:

    call(stdfu.proc-apply <list> <func-or-proc>) -> <list>

### zip
Given two lists as arguments creates map so that items in first list
are keys and items in second list are corresponding values.

type: function

Arguments are:

1. list of items for map keys
2. list of items for map values

Length of lists need to be same.

Format:

    call(stdfu.zip <list> <func>) -> <list>

Example:

```
call(stdfu.zip list(1 2 3) list('a' 'b' 'c'))

-> map(3 : 'c', 2 : 'b', 1 : 'a')
```

### max
Iterates through list (given as 1st argument) to find maximum value in list. 
Meaning of maximum is defined by function given as 2nd argument.

type: function

Arguments are:

1. list of items from which maximum is found
2. function which selects one of two given arguments

Format of function (2nd argument):

    func(<one-value> <other-value>) -> <chosen-value>

Format:

    call(stdfu.zip <list> <func>) -> <list>

Example:

```
data = list(1 2 4 2 3)
call(stdfu.max data func(x y) if(gt(x y) x y) end)

-> 4
```

### merge
Merges several maps to one map.

type: function

There's two way to use that:

1. provide conflict-handler function as 1st argument
2. not to provide conflict handler -> default handler is used

Conflict handler is called if there's same key many times.

Conflict handler format is:

    func(<key> <value-1> <value-2>) -> list(<bool> <chosen value>)

If handler returns list(true chosen-value) then chosen-value is 
value to be used in map for that key.
Default conflict handler just chooses one key-value.

Format:

    call(stdfu.merge <map> <map> <map> ...) -> <map>
    call(stdfu.merge <conflict-handler-func> <map> <map> <map> ...) -> <map>

Example 1: Without conflict handler

```
call(stdfu.merge map(1 2 3 4) map(5 6 7 8) map('a' 'b' 1 3))

-> map(5 : 6, 7 : 8, 'a' : 'b', 3 : 4, 1 : 3)
```

Example 2: With conflict handler

```
conflict-handler = func(key val1 val2) list(true val2) end
call(stdfu.merge conflict-handler map(1 2 3 4) map(5 6 7 8) map('a' 'b' 1 3))

-> map(5 : 6, 7 : 8, 'a' : 'b', 3 : 4, 1 : 2)
```

### select-keys
Creates new map on basis of map given as 1st argument which contains only keys given as a list as 2nd argument.

Non-existing keys in list (2nd argument) does not cause any error (those are just not included in result map).

type: function

Arguments are:

1. source map
2. list of selected key values

Return value is result map.

Format:

    call(stdfu.select-keys <source:map> <selected-keys:list>) -> <map>

Example:

```
call(stdfu.select-keys map('name' 'Bob' 'age' 40 'gender' 'male') list('name' 'age'))

-> map('name' : 'Bob', 'age' : 40)
```

### group-by
Creates map by applying grouping function (given as 2nd argument) to map
key-values or list items (map/list given as 1st argument).

type: function

Arguments are:

1. list or map which is to be grouped
2. grouping function

Grouping funtion for list is in format:

    func(<item>) -> list(<key> <value>)

Grouping funtion for map is in format:

    func(<item>) -> list(<key> <value>)

Format:

    call(stdfu.group-by <map/list> <grouper-func>) -> <map>

Example: grouping list based on type of each item

```
call(stdfu.group-by list(1 'text' 0.5 0.25 list() 10) func(item) list(type(item) item) end)

-> map('list' : list(list()), 'int' : list(1, 10), 'string' : list('text'), 'float' : list(0.5, 0.25))
```

Example: grouping map so that values are keys in new map

```
call(stdfu.group-by map('key-1' 'val-1' 'key-2' 'val-1' 'key-3' 'val-2') func(key value) list(value key) end)

-> map('val-1' : list('key-2', 'key-1'), 'val-2' : list('key-3'))
```

### chain
Applies list of functions to input data so that output of function is input of next function
(1st argument is input value and 2nd argument is list of functions).

type: function

Format:

    call(stdfu.chain <input-value> <list-of-functions>) -> <result-value>

Example:

```
func-chain = list(
    func(value) str(value) end
    func(value) plus('<' value '>') end
    func(value) map('len' len(value) 'value' value) end
)
call(stdfu.chain 100 func-chain)

-> map('len' : 5, 'value' : '<100>')
```

### pipe
Creates composite function of functions in list (given as argument).

type: function

Format:

    call(stdfu.pipe <function-list>) -> <function>

Example:

```
func-chain = list(
    func(value) str(value) end
    func(value) plus('<' value '>') end
    func(value) map('len' len(value) 'value' value) end
)
composite-func = call(stdfu.pipe func-chain)
call(composite-func 100)

-> map('len' : 5, 'value' : '<100>')
```

### proc-pipe
Is similar to **stdfu.pipe** with difference that it returns procedure
instead of function.

Format:

    call(stdfu.proc-pipe <function-list>) -> <procedure>

### applies-for-any
Returns whether condition (function given as 2nd argument) applies for
any item in list (given as 1st argument).

type: function

Condition function format is:

    func(<item>) -> bool (true if conditon applies, false otherwise)

Format:

    call(stdfu.applies-for-any <list> <condition-func>) -> bool

Example:

```
data = list('some' 'text' 10 'more')
# check if any of items in list is string
call(stdfu.applies-for-any data func(item) eq(type(item) 'string') end)

-> true
```

### applies-for-all
Returns whether condition (function given as 2nd argument) applies for
all items in list (given as 1st argument).

type: function

Condition function format is:

    func(<item>) -> bool (true if conditon applies, false otherwise)

Format:

    call(stdfu.applies-for-all <list> <condition-func>) -> bool

Example:

```
data = list('some' 'text' 10 'more')
# check if all items in list are strings
call(stdfu.applies-for-all data func(item) eq(type(item) 'string') end)

-> false
```

### loop
Wrapper function for using **while** -operator so that handler given as 1st argument is
called for each item in list given as 2nd argument. Handler returns next result data.
Return value is result of iteration.

Note. this uses while -operator so tail call optimization is applied (avoiding limitless
stack usage).

type: function

Arguments:

1. handler function which is called for each item
2. list which is iterated
3. initial result value

Handler function format is:

    func(<item> <cumulative-result>) -> <next-cumulative-result>

Arguments for handler function are:

1. list item
2. previous result value

Return value of handler function is next result value.

Format:

    call(stdfu.loop <handler-func> <list> <initial-result>) -> <result-value>

Return value: result value of iteration

Example: Counting frequencies of characters in string

```
freq-of-characters-in-string = func(in-string)
	import stdfu

	char-count-mapper = func(char result)
		found char-count = getl(result char):
		if( found
			put(del(result char) char plus(char-count 1))
			put(result char 1)
		)
	end

	call(stdfu.loop char-count-mapper split(in-string '') map())
end

call(freq-of-characters-in-string 'count characters in this')

-> map('h' : 2, 't' : 3, 'r' : 2, 's' : 2, 'u' : 1, 'o' : 1, 'n' : 2, 'i' : 2, 'a' : 2, 'c' : 3, ' ' : 3, 'e' : 1)
```

### ploop
Similar to **stdfu.loop** but is procedure (instead of function) and handler given as 1st argument can be procedure.

type: procedure

Format:

    call(stdfu.ploop <handler-func-or-proc> <list> <initial-result>) -> <result-value>


### pairs-to-map
Converts list of pairs (pair = list of two items) to map.
Each pair is added to map so that 1st item in pair is key
and 2nd item in pair is the value. 
List of pairs is given as argument.

type: function

Format:

    call(stdfu.pairs-to-map <list-of-pair-lists>) -> <map>

Return value: map

Example: 

```
conv-to-str = func(m)
	import stdfu

	handler = func(item result)
		key value = item:
		new-pair = list(str(key) str(value))
		append(result new-pair)
	end

	kv-list-1 = call(stdfu.loop handler keyvals(m) list())
	kv-list-2 = call(stdfu.apply kv-list-1 func(item) key value = item: list(sprintf('key:%s' key) value) end)
	call(stdfu.pairs-to-map kv-list-2)
end

call(conv-to-str map(1 10 2 20 3 30))

-> map('key:3' : '30', 'key:1' : '10', 'key:2' : '20')
```

### pre-decorate
Returns decorated function which calls pre-decorator function (1st argument) before calling actual 
target function (2nd argument).
Pre-decorator function returns list of arguments which are delivered to target function.

type: function

Format:

    call(stdfu.pre-decorate <pre-decorator-func> <target-func>) -> <decorated-func>

Return value: function

### post-decorate
Returns decorated function which calls post-decorator function (2nd argument) after calling actual 
target function (1st argument).
Post-decorator function receives as arguments:

1. First argument is return value from target-function
2. Following arguments are arguments which were delivered to target function

type: function

Format:

    call(stdfu.post-decorate <target-func> <post-decorator-func>) -> <decorated-func>

Return value: function

Example: 

```
ns main

target-function = func(p1 p2)
	_ = print('here in target function')
	plus(p1 p2)
end

change-args-to-string = func(a b)
	_ = print('before calling target function, arguments:' a ', ' b)
	list(str(a) str(b))
end

change-return-value-to-int = func()
	retval = head(argslist())
	args = rest(argslist())
	_ = print('post decorator: target function returned return value: ' retval ', type: ' type(retval))
	_ = print('post decorator: arguments are:' args)
	conv(retval 'int')
end

main = proc()
	import stdfu
	
	new-function-1 = call(stdfu.pre-decorate change-args-to-string target-function)
	new-function-2 = call(stdfu.post-decorate new-function-1 change-return-value-to-int)
	
	retv = call(new-function-2 10 20)
	list(retv type(retv))
end

endns

->
before calling target function, arguments:10, 20
here in target function
post decorator: target function returned return value: 1020, type: string
post decorator: arguments are:list(10, 20)
list(1020, 'int')
```

### p-pre-decorate
Same as **pre-decorate** but allows procedure being decorated also.

### p-post-decorate
Same as **post-decorate** but allows procedure being decorated also.

### write-if-found
Returns map which is based on map given as 1st argument to which
key-values from 2nd argument map are overwritten for keys which already exist.

type: function

Format:

    call(stdfu.write-if-found <base-map> <delta-map>) -> <map>

Example: 

```
call(stdfu.write-if-found map('A' 1 'B' 2) map('B' 3 'C' 4))
-> map('A' : 1, 'B' : 3)
```

### write-all
Returns map which is based on map given as 1st argument to which
key-values from 2nd argument map are written.

type: function

Format:

    call(stdfu.write-all <base-map> <delta-map>) -> <map>

Example: 

```
call(stdfu.write-all map('A' 1 'B' 2) map('B' 3 'C' 4))
-> map('C' : 4, 'B' : 3, 'A' : 1)
```

### write-if-not-found
Returns map which is based on map given as 1st argument to which
key-values from 2nd argument map are written for keys which
don't exist yet.

type: function

Format:

    call(stdfu.write-if-not-found <base-map> <delta-map>) -> <map>

Example: 

```
call(stdfu.write-if-not-found map('A' 1 'B' 2) map('B' 3 'C' 4))
-> map('C' : 4, 'B' : 2, 'A' : 1)
```

