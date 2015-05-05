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

