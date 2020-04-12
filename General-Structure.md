# General structure

FunL source files extension is assumed to be ".fnl".

FunL source file implements module (namespace) which is defined to namespace block:

    ns <module>
    import <some-module-name>
    <symbol> = <expression>
    <symbol> = <expression>
    ...
    endns 

Example module:

    ns mymodule
    
    # symbol my-example contains string value
    my-example = 'some text...'
    
    # just some test function which gives sum ofs two parameters 
    my-adder = proc(a b)
      plus(a b)
    end
    
    endns


Namespace consists of let-definitions and module imports. Let-definition assigns value (evaluated from expression) to symbol. Module import brings some other module definitions visible to current namespace.

By default interpreter (funla) assumes that given source file is "main" namespace and there is proc/func named "main" and execution starts by calling that. 

With option -mod some other namespace/module can be given as target. 

With option -name some other proc/func (than "main") can be given as entrypoint.


