# jblinktree

Easy to use b-link tree implementations.
B-link tree is thread safe map. 
Implementations is based on "Efficient Locking for Concurrent Operations on B-Trees" 
written by Philip L. Lehman and S. Bing Yao at 1981.

## Original algorithm problems

original Lehman and Yao algorithm doesn't solve some problems:

1. how to split root node, when is full and new value should be inserted
2. what to do with leaf nodes without key, value pairs

### 1) root node splitting

Root node is split like any other nodes. Only is necessary to make sure that only one thread splitting root node.

### 2) empty nodes

