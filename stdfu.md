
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

### generate

### apply

### zip

### max

### merge

### group-by

### chain

### pipe

### proc-pipe

### applies-for-any

### applies-for-all

