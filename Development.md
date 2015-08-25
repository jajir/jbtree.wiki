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
