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
Here are couple of examples of using fibers and channels:

### ping pong example
Two fibers are created to exchange increasing counter via channels (each have own channel) until 
certain counter limit is reached. Main program/fiber sleeps one second so that program doesn't exit
immediately.

Example:

    ns main
    
    wait-and-reply = proc(my-ch peer-ch myname limit)
      import stdio
      call(proc()
        num = recv(my-ch)
        _ = call(stdio.printf '%s: received: %d\n' myname num)
        _ = send(peer-ch plus(num 1))
        while(gt(limit num) 'this value is useless')
      end)
    end
    
    main = proc()
      ping-ch pong-ch = list(chan() chan()):
      limit = 5
      _ = spawn(
        # "ping" fiber created
        call(proc()
          _ = send(pong-ch 1)
          call(wait-and-reply ping-ch pong-ch 'ping' limit)		
        end)
    
        # "pong" fiber created
        call(wait-and-reply pong-ch ping-ch 'pong' limit)
      )
      import stdtime
      call(stdtime.sleep 1)
    end
    
    endns

And run it:

    ./funla pingpong.fnl
    pong: received: 1
    ping: received: 2
    pong: received: 3
    ping: received: 4
    pong: received: 5
    ping: received: 6
    true

### Work partition for several fibers
Three worker fibers are created so that each is given number for which it needs
to calculate so-called triangular number (1+2+3+4+...+N) and write result to result channel.
Main program/fiber is receiving results of workers from one channel and sums those and when
all result are received sum of all is returned.

Example:

    ns main
    
    reply-ch = chan()
    
    worker = proc(ch)
      import stdfu
      number-list = call(stdfu.generate 0 minus(recv(ch) 1) func(x) plus(x 1) end)
      send(reply-ch call(stdfu.foreach number-list func(item sum) plus(item sum) end 0))
    end
    
    wait-results = proc(limit)
      gather = proc(count sum)
        while( gt(limit count)
          plus(count 1)
          plus(sum recv(reply-ch))
          sum
        )
      end
    
      call(gather 0 0)
    end
    
    main = proc()
      ch1 ch2 ch3 = list(chan() chan() chan()):
      _ = spawn(call(worker ch1) call(worker ch2) call(worker ch3))
      l = list(send(ch1 2) send(ch2 4) send(ch3 6))
      sprintf('sum is %d' call(wait-results len(l)))
    end
    
    endns

And running it results:

    'sum is 34'

## Receiving from channels with select
With _select_ -operator fiber can wait values from several channels at the same time.

In this example there's responder -fiber which responds once and not after that.
Main fiber makes request twice to responder. Request is made by sending request to
channel and setting timer and waiting answer from responder of timer in _select_.
So first time respond comes but second time timer expires (which sends value to timer
channel).

Example:

    ns main
    
    responder = proc(ch)
      request = recv(ch)
      replych = get(request 'replych')
      _ = send(replych 'this is ok reply')
      recv(ch)
      # then exiting from fiber, not responding anymore
    end
    
    second = 1000000000
    
    make-requests = proc(ch)
      replych = chan()
      
      request-and-wait-reply = proc()
        request = map('replych' replych)
        _ = send(ch request)
        timeout-ch = chan()
    
        import stdtime
        _ = call(stdtime.newtimer mul(1 second) timeout-ch 'timeout')
    
        select(
          replych     func(v) sprintf('got response: %s' str(v)) end
          timeout-ch  func(v) v end
        )
      end
    
      _ = print('req-reply: ' call(request-and-wait-reply))
      _ = print('req-reply: ' call(request-and-wait-reply))
      true
    end
    
    main = proc()
      ch = chan()
      resp-fib = spawn(call(responder ch))
      call(make-requests ch)
    end
    
    endns

And running it results:

    req-reply: got response: this is ok reply
    req-reply: timeout
    true

## Thread-safe reference type
[stdvar](https://github.com/anssihalmeaho/funl/wiki/stdvar) standard library provides **var-ref**
type which can be updated and read by several fibers safely. It might be a bit more efficient way
to share data between fibers compared to separate server-fiber with channels.

## Catching runtime errors
Runtime error in main program (fiber) causes whole program to exit. Runtime error
in some spawned fiber will cause that fiber exit. Runtime errors can be catched
with _try_ -operator so that those don't cause fiber/program exit.
Only procedures are allowed to use _try_ -operator (not functions).

FunL's _try_ -operator is similar to exception concept used in some languages in sense
that control flow in runtime error situation comes back to _try_ call.

Example: Main program/fiber catches runtime error:

    error-happens = proc()
      this-symbol-is-not-found # makes runtime error
    end
    
    main = proc()
      retvalue = try(call(error-happens) 'this value is returned in case of RTE')
      retvalue
    end
    
    -> 'this value is returned in case of RTE'

Example: spawn fiber which makes runtime error which is catched with _try_: 

    error-happens = proc()
      this-symbol-is-not-found # makes runtime error
    end
    
    main = proc()
      retvalue = spawn(try(
        call(error-happens)
        print('runtime error catched')
      ))
    
      import stdtime
      _ = call(stdtime.sleep 1)  # wait a bit for other fiber to print
      retvalue
    end
    
    ->
    runtime error catched
    true

