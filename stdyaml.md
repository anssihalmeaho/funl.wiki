
# stdyaml
Implements decoding of YAML format.

## Mapping between FunL and YAML data
Mapping values between YAML and FunL values is following:

YAML | FunL value
---- | ----------
Float, like 0.5, 2.0 | float
Integer, like 2 | int
String | string
Boolean (Yes/No) | bool (true/false)
Sequence | list
Mapping | map
null | opaque type: stdyaml.null

### null (opaque type)
Opaque type **stdyaml.null** represent YAML null value. Value **stdyaml.null**
can be used as YAML null as there's no other similar data in FunL for that.

## Functions

### decode
Decodes YAML data to FunL value.

type: function

Format:

    call(stdyaml.decode <data-bytearray>) -> <list: is-ok error-description value>

Return value: list

Returned list contains

1. bool: true if decode succeeded, false otherwise
2. error description (string), '' if succeeded
3. decoded FunL value

