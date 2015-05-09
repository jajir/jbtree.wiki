# TODO

Here is unsorted list of tasks:

* junit test proving that tree is thread safe
* add generic to tree, for example tree<K,V>
* define own data types, that could be used as keys and values
* key should be any comparable data type with fixed length.
* value should by any data type with fixed length 4 bytes. 
* there should be run time message that L parameter 1 is forbidden and 2 is discourage.
* add some node persisting to disk
* tree should support some LRU cache of nodes
* documentations
  * user guide
  * developer guide
  * how to release
  * detail design
* leaf node maybe could hold one key, value pair more in P0 and max value places.
* create fluent API and builder

## Done
* add license headers to files and check it at maven level
* split test to integration and junit
* add line coverage report
* make L custom parameter with some default value
* describe logging
* delete operation
* contains operation
* node locks should be implemented in store not at node

