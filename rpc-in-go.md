# RPC server implementation in Go

FunL RPC (_stdrpc_) server can be also implemented in Go.

Implementation of _stdrpc_ can be used directly from Go.

# Example

## Example RPC server (in Go)
Implementation **go_rpc_server.go**:

```go
package main

import (
	"fmt"
	"time"

	"github.com/anssihalmeaho/funl/funl"
	"github.com/anssihalmeaho/funl/std"
)

// ExternalProcedure is RPC implementation implemented in Go (as external procedure value)
func ExternalProcedure(frame *funl.Frame, arguments []funl.Value) (retVal funl.Value) {
	fmt.Println("Here in ExternalProcedure, args are: -> ", arguments)
	retVal = funl.Value{Kind: funl.StringValue, Data: "Reply from Go RPC"}
	return
}

func main() {
	var err error

	interpreter := funl.NewInterpreter()
	frame := funl.NewTopFrameWithInterpreter(interpreter)
	frame.SetInProcCall(true)

	// Initialize FunL standard libraries
	if err = std.InitSTD(interpreter); err != nil {
		panic(fmt.Errorf("Error in std-lib init (%v)", err))
	}
	if err = funl.InitFunSourceSTD(interpreter); err != nil {
		panic(fmt.Errorf("Error in std-lib (fun source) init (%v)", err))
	}

	// Create server
	server := std.NewRServer(frame, "localhost:9901")

	// Create RPC implementation
	myExtProc := funl.ExtProcType{Impl: ExternalProcedure}
	procVal := funl.Value{Kind: funl.ExtProcValue, Data: myExtProc}

	// And register it to server
	err = server.Register("Go-RPC", procVal)
	if err != nil {
		fmt.Println("Err -> ", err)
		return
	}

	// Main keeps just waiting
	for {
		fmt.Println("...wait...")
		time.Sleep(5 * time.Second)
	}
}
```

## Example RPC client (in FunL)
Implementation **rclient.fnl**:

```
ns main

main = proc()
	import stdrpc

	px = call(stdrpc.new-proxy 'localhost:9901')
	call(stdrpc.rcall px 'Go-RPC' 10 20)
end

endns
```

## Output
Create go.mod:
```
go mod init go_rpc_server
go mod tidy

go build go_rpc_server
```

Server output:
```
./go_rpc_server

...wait...
Here in ExternalProcedure, args are: ->  [10 20]
```

Client output:
```
./funla rclient.fnl

list(true, '', 'Reply from Go RPC')
```

