# Map
Map value is **persistent** collection key-value pairs such that each key value exists at most once in the collection.
Value parts of pairs can be of any type, but keys must be some of following type:

* int
* string
* float
* list (of items being one of these types)
* boolean

Different types of values can exist in keys of same map (as well as in values).

Example:

    ./funla -eval "map(1 'one' '1' 1 0.5 'half' list(1 2) func() 'ok' end)"
    map(0.5 : 'half', '1' : 1, list(1, 2) : func-value: file:  line: 1 pos: 66, 1 : 'one')

Maps are persistent meaning that map values cannot be modified. Adding to map or deleting from map produce new map value leaving original map as it is, so maps are effectively immutable. Performance penalty (copying data) is avoided by usage of structural sharing so that parts of data is shared between versions of maps.
 