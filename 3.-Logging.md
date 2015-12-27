# Logging

In main library there is no logging and no logging configuration.

### JUnit test logging
Library logging is based on [SLF4J](http://www.slf4j.org/) library.
Library doesn't contains any specific logging configuration. 
If there is need of extra logging it could be configured in file 'log4j.properties' like this:

```text
log4j.rootLogger=Warn,console
# Logger for crawl metrics

log4j.logger.com.coroptis.jblinktree=Info,console
log4j.additivity.com.coroptis.jblinktree=false

log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%p [%t] %d{ISO8601} %c %m%n
```

File 'log4j.properties' is standard log4j configuration file.
For more information see [log4j](http://logging.apache.org/log4j/2.x/) documentation.