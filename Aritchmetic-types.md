# Arithmetic types: int and float
Integer values are represented by numbers. Float values are also represented
by numbers but there's also decimal point.

Examples:

    10  # this is int value
    0.25  # this is float value
    div(1.0 4) -> 0.25

Following operators are useful for int- and float-values:

* **plus** : arithmetic sum
* **minus** : arithmetic subtraction
* **mul** : arithmetic multiplication
* **div** : arithmetic division
* **mod** : modulo (**only for int**)
* **gt** : greater than -comparison
* **ge** : greater than or equal -comparison
* **lt** : less than -comparison
* **le** : less than or equal -comparison
* **eq** : equality check
* **float** : converts int to float

## stdmath library
There's also standard library **[stdmath](https://github.com/anssihalmeaho/funl/wiki/stdmath)** which supports wider range of mathematical
operations for float values.

    import stdmath 
    call(stdmath.log10 1500.0)
    
    --> 3.1760912590556813


