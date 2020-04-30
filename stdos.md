
# stdos
Operating system related services.

### getenv
Can be use in two way:

1. get all environment variables (no argument given)
2. get environment variable value corresponding name given as argument (string)

type: procedure

Format:

    call(stdos.getenv <name-string>) -> <list>
    call(stdos.getenv) -> <map>

Return value: 

1. case all read => map, where env.variable names are keys and env. variable values as values
2. list with two items:
     1. bool : true if environment variable found, false otherwise
     2. if found environment variable value (string), '' otherwise

Example: environment variable name given 

    found env-var-value = call(stdos.getenv 'MY_TEST_ENV'):
    sprintf('found: %v, value: %s' found env-var-value)
    -> 'found: true, value: just-test'

### setenv
Sets new value for environment variable, environment variable name is given
as argument and new value.

Arguments:

1. environment variable name (string)
2. new value for environment variable (string)

type: procedure

Format:

    call(stdos.setenv <name-string> <new-value-string>) -> <string>

Return value: 

* '' if set successfully
* otherwise string describing error

### unsetenv
Unsets environment variable, environment variable name is given as argument.

type: procedure

Format:

    call(stdos.unsetenv <name-string> <new-value-string>) -> <string>

Return value: 

* '' if set successfully
* otherwise string describing error

### exit
Causes program (OS process) to exit, call will not return.
Status code to be returned can be given with optional argument (int).
If argument is not given, status code is 0.

type: procedure

Format:

    call(stdos.exit <status-code-int>)
    call(stdos.exit)

Return value: no return value, call does not return

### reg-signal-handler
Registers signal handler. 

type: procedure

Arguments:

1. procedure which is called when signal is received
2. N times -> signal number (int) which is to be handled with handler

Handler format: 

    proc(signal-number signal-text) ... end

Format:

    call(stdos.reg-signal-handler <handler-procedure> <signal-num-1> <signal-num-2> ...) -> true

Return value: true

Example:

    handler = proc(sig text) call(stdio.printf 'signal received: %d, %s\n' sig text) end
    _ = call(stdos.reg-signal-handler handler 2)
    
    import stdtime
    call(stdtime.sleep 5)
    
    -->
    <ctrl-c>
    signal received: 2, interrupt
    <ctrl-c>
    signal received: 2, interrupt
    <sleeping>
    true

