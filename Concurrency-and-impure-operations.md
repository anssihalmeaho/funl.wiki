# Concurrency and impure operations
In FunL concurrency is achieved by usage of **fibers**, fiber is lightweight unit
of execution (coroutine) run by pool of OS level threads. Fibers are implemented
as Go's goroutines. Fibers can communicate and synchronize by using **channels**.
Communication via channels is synchronous in such way that fibers need to "meet"
at the channel (rendezvous point) before proceeding. Channels are implemented
as Go's channels.

Operators to be used for fibers and channel communication:

* **spawn** : creates fiber
* **chan** : creates channel
* **send** : puts value to channel
* **recv** : gets value from channel
* **select** : receives from several channels and calls related function/procedure

Fiber spawning and channel communication are not allowed to be done in
functions as those may cause side-effects.

## Persistent data is safe for concurrent access
Maps, lists and strings are immutable values in FunL so those can be accessed
simultaneously by several fibers.
 
**Note**. implementation doesn't need to use any mutexes or other locking in order to access those
datastructures because _structural sharing_ is utilized. 

Immutability of strings is inherited from Go's string implementation (string are immutable in Go).

## Using fibers sending and receiving via channels
...examples...

## Receiving from channels with select
...example...

## Catching runtime errors
Runtime error in main program (fiber) causes whole program to exit. Runtime error
in some spawned fiber will cause that fiber exit. Runtime errors can be catched
with _try_ -operator so that those don't cause fiber/program exit.
Only procedures are allowed to use _try_ -operator (not functions).

FunL's _try_ -operator is similar to exception concept used in some languages in sense
that control flow in runtime error situation comes back to _try_ call.

...example...

