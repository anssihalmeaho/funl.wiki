
# External modules
External modules are modules implemented with Go language
(those modules can be accessed from FunL code as any modules).

## Opaque Values
Sometimes external code (Go) needs to use datastructures of its
own so that its details shouldn not be visible to FunL code.
For such cases external modules may use [Opaque Type](https://github.com/anssihalmeaho/funl/wiki/Opaque-Value)

## Plugin modules
External modules can be implemented as dynamically loadable libraries
in Linux, FreeBSD and macOS: [Plugin Modules](https://github.com/anssihalmeaho/funl/wiki/plugin-modules)
