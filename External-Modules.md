
# External modules
External modules are modules implemented with Go language
(those modules can be accessed from FunL code as any modules).

There are following ways to implement Go extension modules:

1. Extensions as Go plugins (_preferred, but does not work in Windows_)
2. Defining additional Go modules by using FunL as embedded language
3. Modifying _funl_ repository by adding Go extensions to _std_ -package

#### Opaque Values
Sometimes external code (Go) needs to use datastructures of its
own so that its details shouldn not be visible to FunL code.
For such cases external modules may use [Opaque Type](https://github.com/anssihalmeaho/funl/wiki/Opaque-Value)

## Plugin modules
External modules can be implemented as dynamically loadable libraries
in Linux, FreeBSD and macOS: [Plugin Modules](https://github.com/anssihalmeaho/funl/wiki/plugin-modules)

## Defining additional modules by using FunL as embedded
When using FunL as [embedded](https://github.com/anssihalmeaho/funl/wiki/Using-FunL-as-embedded-language) to Go application it's possible to define own built-in modules.

## Extending built-in modules with own ones
By cloning FunL repository and adding own built-in modules is possible.
Technically those would be part of **std** package (.go files are put to **/std** directory).

Registration of procedures/funtions would happen in extension module's **init()** -function
in which **funl.AddExtensionInitializer** should be called to add initializer function
for extension module.

```go
func AddExtensionInitializer(initializer func() error)
```

Example: _ext.go_:

```go
package std

import (
	"github.com/anssihalmeaho/funl/funl"
)

func init() {
	funl.AddExtensionInitializer(initMyExt)
}

func initMyExt() (err error) {
	stdModuleName := "my-extension"
	topFrame := &funl.Frame{
		Syms:     funl.NewSymt(),
		OtherNS:  make(map[funl.SymID]funl.ImportInfo),
		Imported: make(map[funl.SymID]*funl.Frame),
	}
	stdBytesFuncs := []stdFuncInfo{
		{
			Name:   "myproc",
			Getter: getMyProc,
		},
	}
	err = setSTDFunctions(topFrame, stdModuleName, stdBytesFuncs)
	return
}

func getMyProc(name string) stdFuncType {
	return func(frame *funl.Frame, arguments []funl.Value) (retVal funl.Value) {
		retVal = funl.Value{Kind: funl.StringValue, Data: "This is my extension"}
		return
	}
}
```

Using that:

    ./funla -eval "call(proc() import my-extension call(my-extension.myproc) end)"
    -> 'This is my extension'

