# List
List is container of values in which order of items in maintained. List items can be values of any type.

List is persistent so list value is immutable, meaning that list value cannot be modified. Additions, removing extending etc. operations return new list value (original list value remaining the same).

List is implemented as kind of double-ended queue, so that performance penalty (copying data) is avoided by using _structural sharing_ so that parts of data is shared between versions of lists.

Implementation of list is inspired by Chris Okasaki's book _Purely Functional Data Structures_.
[Okasaki, Chris (1998). Purely functional data structures (1 ed.). Cambridge, U.K.: Cambridge University Press. ISBN 9780521631242](https://www.cambridge.org/core/books/purely-functional-data-structures/0409255DA1B48FA731859AC72E34D494)
