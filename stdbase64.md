
# stdbase64
Implements encoding and decoding of base64 encoding as defined by RFC 4648.

## Functions

### encode
Encodes **opaque:bytearray** value to base64 encoded string.

type: function

Format:

    call(stdbase64.encode opaque:bytearray) -> list(is-ok error-description base64-string)

Return value: list

Returned list contains

1. bool: true if encode succeeded, false otherwise
2. error description (string), '' if succeeded
3. target data base64 encoded string

### decode
Decodes base64 encoded string to **opaque:bytearray**.

type: function

Format:

    call(stdbase64.decode base64-string) -> list(is-ok error-description opaque:bytearray)

Return value: list

Returned list contains

1. bool: true if decode succeeded, false otherwise
2. error description (string), '' if succeeded
3. decoded value (opaque:bytearray)

