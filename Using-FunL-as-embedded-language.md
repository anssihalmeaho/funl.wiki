# Usage as embedded language
FunL can be used is Go application also so that application defines its own main package and main function in Go.

First _funl_ needs to be fetched as Go package:

    go get github.com/anssihalmeaho/funl

FunL interpreted is executed from application code by calling **funl.FunlMainWithArgs**:

```go
func FunlMainWithArgs(content string, argsItems []*Item, name, srcFileName string, initSTD func() error) (retValue Value, err error)
```

In this call **initSTD** function is called by FunL interpreter to initialize built-in libraries/modules.
If just normal standard libraries are used **std.InitSTD** can be given.

**Note.** application can add own external module implementations as built-in libraries by defining own
**initSTD** function which is given to **funl.FunlMainWithArgs**.

Example: application using FunL in embedded way (_embedded_appl.go_):

```go
package main

import (
	"fmt"

	"github.com/anssihalmeaho/funl/funl"
	"github.com/anssihalmeaho/funl/std"
)

func main() {
	body := "import stdfu call(stdfu.filter list(1 2 3) func(x) true end)"
	program := fmt.Sprintf("ns main main = proc() %s end endns", body)

	retv, err := funl.FunlMainWithArgs(program, []*funl.Item{}, "main", "dummy.fnl", std.InitSTD)
	if err != nil {
		fmt.Println("Error: ", err)
		return
	}
	fmt.Println(fmt.Sprintf("Result is %v", retv))
}
```

Running example application prints:

    go run embedded_appl.go
    -> Result is list(1, 2, 3)

