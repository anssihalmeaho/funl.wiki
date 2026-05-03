# stdcal
Provides calendar and clock time related services.

## Opaque types

### opaque:time
Represents time/date value.

### opaque:location
Represents location.

## Procedures/Functions

### now
Gives current time (procedure).

Format:

```
call(stdcal.now) -> <opaque:time>
```

### sub
Returns duration between two (opaque) time values (function).
Return value is duration as nanoseconds (int).

Format:

```
call(stdcal.sub <opaque:time> <opaque:time>) -> int
```

### add
Returns (opaque) time value added with given duration (function).

Format:

```
call(stdcal.add <opaque:time> <duration:int>) -> <opaque:time>
```

### parts
Returns parts of given (opaque) time as map (function).

Format:

```
call(stdcal.parts <opaque:time>) -> <map>
```

map values are:

| key | value | 
| --- | ----- |
| 'year' | int |
| 'month' | int |
| 'month-name' | string |
| 'day' | int |
| 'weekday-name' | string |
| 'weekday' | int |
| 'hour' | int |
| 'min' | int |
| 'sec' | int |

### utc
Returns (opaque) time for given time where location is set to UTC (function).

Format:

```
call(stdcal.utc <opaque:time>) -> <opaque:time>
```

### local
Returns (opaque) time for given time where location is set to local (function).

Format:

```
call(stdcal.local <opaque:time>) -> <opaque:time>
```

### to-unix
Returns unix time (int) for given (opaque) time (function).

Format:

```
call(stdcal.to-unix <opaque:time>) -> <int>
```

### from-unix
Returns (opaque) time for given unix time corresponding to the given Unix time (function).
First argument is seconds and second argument nanoseconds since January 1, 1970 UTC.

Format:

```
call(stdcal.from-unix <sec:int> <nsec:int>) -> <opaque:time>
```

### parse
Parse parses a formatted string and returns the time value it represents (function).

Format:

```
call(stdcal.parse <layout:string> <time-value:string>) -> list(<ok:bool> <err:string> <opaque:time>)
```

### parse-in-location
Is like **stdcal.parse** but differs in two important ways.
First, in the absence of time zone information, **stdcal.parse** interprets a time as UTC, 
**stdcal.parse-in-location** interprets the time as in the given location.
Second, when given a zone offset or abbreviation, **stdcal.parse** tries to match it against the Local location,
**stdcal.parse-in-location** uses the given location.

Format:

```
call(stdcal.parse-in-location <layout:string> <time-value:string> <location:opaque-time>) -> list(<ok:bool> <err:string> <opaque:time>)
```

### format
Returns a textual representation of (opaque) time formatted according to the layout defined by 2nd argument.

Format:

```
call(stdcal.format <opaque:time> <layout:string>) -> <string>
```

### fixed-zone
Returns (opaque) location that always uses the given zone name and offset (seconds east of UTC).

Format:

```
call(stdcal.fixed-zone <zone-name:string> <offset:int>) -> <opaque:location>
```

### load-location
Returns (opaque) location with the given name.

Format:

```
call(stdcal.load-location <zone-name:string>) -> list(<ok:bool> <err:string> <opaque:location>)
```

### date
Returns (opaque) time corresponding to **yyyy-mm-dd hh:mm:ss + nsec nanoseconds** in the appropriate zone for that time in the given
(opaque) location.

Format:

```
call(stdcal.date <year:int> <month:int> <day:int> <hour:int> <min:int> <sec:int> <nsec:int>) -> <opaque:time>
```

