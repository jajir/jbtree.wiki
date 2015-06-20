# jblinktree

Easy to use b-link tree implementations.
B-link tree is thread safe map. 
Implementations is based on "Efficient Locking for Concurrent Operations on B-Trees" 
written by Philip L. Lehman and S. Bing Yao at 1981.

## Original algorithm problems

original Lehman and Yao algorithm doesn't solve some problems:

1. how to split root node, when is full and new value should be inserted
2. what to do with leaf nodes without key, value pairs
3. insert operation record node path to leaf node where value should be placed in stack. Stack could be incorrect in case of parallel root node split.

### 1) root node splitting

Root node is split like any other nodes. Only is necessary to make sure that only one thread splitting root node.

### 2) empty nodes

### 3) invalid stack

Easies approach is to split last node in stack and than finish operation. Both parts of node will be reachable. One only by link pointer. Tree will remain consistent.

