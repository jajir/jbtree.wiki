# How contribute to project


## Generate project documentation

If you would like to see project report than generate maven site:

```text
mvn clean site
```
after that at ./taget/site/index.html will be generated project documentation including line coverage reposts and test reports.

## Prepare release

Before releasing run all integration test:

```text
mvn test -P integration
```

## Tree terminology

![Tree image](https://raw.githubusercontent.com/jajir/jblinktree/master/jbtree/src/images/tree.gif)

In a tree green nodes are leaves, yellow nodes are non-leaves and blue one is root node.

## Debug tree image

In many cases is useful to see state of tree. Following tree was created by grapgviz from tree.

![Tree example image](https://raw.githubusercontent.com/jajir/jblinktree/master/jbtree/src/images/simple-tree.png)

## How to create tree image

### Generate .dot file
Following code example create tree with special exception handling. When exception occurs exception handler save all nodes state to file "./pok.dot".
```java
Map<Integer, Integer> tree = TreeBuilder.builder().setL(2).setKeyType(Types.integer())
		.setValueType(Types.integer()).setTreeWrapper("./pok.dot").build()
```
### Generate image from .dot file

Requirement is installed [GraphViz](http://www.graphviz.org/). Following command generate pok.png image from pok.dot file.
```text
dot -Tpng pok.dot -o pok.png
```
