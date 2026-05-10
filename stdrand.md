# stdrand
Provides pseudo-random values generators.

## Procedures

### int
Returns non-negative pseudo-random int -type value.

Format:

```
call(stdrand.int) -> int
```

### intN
Returns pseudo-random int -type value from range 0-N, where N is int value given as argument.

Format:

```
call(stdrand.intN <int>) -> int
```

### float
Returns pseudo-random float -type value in range 0.0-1.0.

Format:

```
call(stdrand.float) -> float
```

### string
Returns pseudo-random string, length of string is given as argument.

Format:

```
call(stdrand.string <length:int>) -> string
```

### perm
Returns list N int's, a pseudo-random permutation of the integers in range 0..N-1 (N given as argument).

Format:

```
call(stdrand.perm <range:int>) -> list
```

