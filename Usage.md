# How to use it

Currently tree could be initialized in a following way:

```Java
JbTree tree = TreeBuilder.builder().setL(2).build();
```
Value could inserted removed in the following way:

```Java
JbTree tree = TreeBuilder.builder().setL(2).build();

tree.insert(3, 122);

tree.remove(3);
```
Values can be searched:


```Java
JbTree tree = TreeBuilder.builder().setL(2).build();

tree.insert(3, 122);

Integer i = tree.search(3);
System.out.println(i);
```
