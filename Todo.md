# TODO

Here is unsorted list of tasks:

* increase junit test line coverage at 80%, not important
* documentations
  * user guide
  * developer guide
  * how to release
  * detail design
* improve node store implementation (for example: nodeId = chunkId * chunkSize + chunkPosition)
* boxing/unboxing problem - it limit performance
* lot of objects are initialised - it limit performance

## Done
* key should be any comparable data type with fixed length.
* value should by any data type with fixed length 4 bytes. 
* define own data types, that could be used as keys and values
* add generic to tree, for example tree<K,V>
* make insert operation thread safe 
* add license headers to files and check it at maven level
* split test to integration and junit
* add line coverage report
* make L custom parameter with some default value
* describe logging
* delete operation
* contains operation
* node locks should be implemented in store not at node
* create fluent API and builder
* junit test proving that tree is thread safe
* make delete operation thread safe
* try to prove thread save (with http://babelfish.arc.nasa.gov/trac/jpf)

##Out of scope
* add some node persisting to disk
* tree should support some LRU cache of nodes
