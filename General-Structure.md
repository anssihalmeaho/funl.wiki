# Language
## General structure
FunL source file implements module (namespace) which is defined to namespace block:

    ns <module>
    import <some-module-name>
    <symbol> = <expression>
    <symbol> = <expression>
    ...
    endns 

Namespace consists of let-definitions and module imports. Let-definition assigns value (evaluated from expression) to symbol. Module import brings some other module definitions visible to current namespace.

By default interpreter (funla) assumes that given source file is "main" namespace and there is proc/func named "main" and execution starts by calling that. With option -mod some other namespace/module can be given as target. With option -name some other proc/func (than "main") can be given as entrypoint.
  

