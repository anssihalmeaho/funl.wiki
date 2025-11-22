
# stdcsv
Implements conversion to/from CSV formatted data ([RFC 4180](https://rfc-editor.org/rfc/rfc4180.html)).

## Functions

### read-all
Converts CSV formatted data given as argument (opaque bytearray) to list of lines.
Each line is list which contains fields (strings) in order.

type: function

Format:

`call(stdcsv.read-all opaque:bytearray) -> list(is-ok error-description list:lines)`

Return value: list

Returned list contains

1. bool: true if succeeded, false otherwise
2. error description (string), '' if succeeded
3. list of lines

### write-all
Converts list of lines given as argument to CSV formatted bytearray.
Each line is list which contains fields (strings) in order.

type: function

Format:

`call(stdcsv.write-all list:lines) -> list(is-ok error-description opaque:bytearray)`

Return value: list

Returned list contains

1. bool: true if succeeded, false otherwise
2. error description (string), '' if succeeded
3. bytearray in CSV format

