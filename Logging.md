
For our project, we've decided to work with the Logback project which implements the SLF4J logging API.

# SLF4J API
The Simple Logging Facade for Java (SLF4J) serves as a simple facade or abstraction for various logging frameworks (taken from [SLF4J user manual](https://www.slf4j.org/manual.html)). The SLF4J decouples the logging API from its implementation, i.e it eliminates the dependency on a concrete logging system and therefore, switching back-end implementation in the future should not be a problem.
 
Usage example of SLF4J:
```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class HelloWorld {
  public static void main(String[] args) {
    Logger logger = LoggerFactory.getLogger(HelloWorld.class);
    logger.info("Hello World");
  }
}
```
(_code taken from [SLF4J user manual](https://www.slf4j.org/manual.html)_)

After compiling and running the program above, the following output will result in the console:

`0 [main] INFO HelloWorld - Hello World`

This output basically means that a Logger named `HelloWorld` logged the message `Hello World` at the `INFO` level. There are several basic levels:
* **ALL** - The ALL has the lowest possible rank and is intended to turn on all logging.
* **DEBUG** - The DEBUG Level designates fine-grained informational events that are most useful to debug an application.
* **ERROR** - The ERROR level designates error events that might still allow the application to continue running.
* **FATAL** - The FATAL level designates very severe error events that will presumably lead the application to abort.
* **INFO** - The INFO level designates informational messages that highlight the progress of the application at coarse-grained level.
* **TRACE** - The TRACE Level designates finer-grained informational events than the DEBUG
* **OFF** - The OFF has the highest possible rank and is intended to turn off logging.

(_taken from [Level class documentation](https://www.slf4j.org/api/org/apache/log4j/Level.html)_)

# Logback
As stated above, Logback implements the SLF4J API.
### Why Logback (and not log4j for example)?
The [official Logback website](https://logback.qos.ch/reasonsToSwitch.html) lists numerous reasons for to why you should prefer Logback over log4j. The first paragraph from the link:
_"Logback brings a very large number of improvements over log4j, big and small. They are too many to enumerate exhaustively. Nevertheless, here is a non-exhaustive list of reasons for switching to logback from log4j. Keep in mind that logback is conceptually very similar to log4j as both projects were founded by the same developer. If you are already familiar with log4j, you will quickly feel at home using logback. If you like log4j, you will probably love logback."_
### Installation
If you're using Maven to manage your java project, simply add:
```
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.2.2</version>
</dependency>
```
to your `pom.xml` file, and it will automatically pull-in slf4j-api.jar and logback-core.jar into your project due to Maven's transitivity rules.
### Configuration
Configuring Logback lets us decide on things like: the pattern of the logs, redirection of all the logging, the level at which messages are printed and many more ([full detailed explanation of Logback configuration](https://logback.qos.ch/manual/configuration.html).  Logback can be configured via an XML file named `logback.xml`. The file is located in `src/main/resources` in our project. For now, we've configured Logback to redirect all the logging into the console and into a file named `debug.log`, and we've kept the default pattern of the logs. 
 
# Our Wrapper Class
We want to be able to log events from every class in the project, and we want to do that using only one Logger instance. Inorder to do that, we've implemented a public static class that wraps a Logger instance and implements some of the functions from the [Logger interface](https://www.slf4j.org/api/org/slf4j/Logger.html) (the function that we will actually use). We called this class `Log`:
```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public final class Log { // final because it supposed to be a static class so there's no sense in inheriting this class
	private static Logger logger = LoggerFactory.getLogger("Log");
	
	private Log(){ // we don't want more than one instance

	}
	
	public static void debug(String msg){
		logger.debug(msg);
	}
	
	public static void error(String msg){
		logger.error(msg);
	}
	
	public static void info(String msg){
		logger.info(msg);
	}
	
	public static void trace(String msg){
		logger.trace(msg);
	}
	
	public static void warn(String msg){
		logger.warn(msg);
	}
}
```
 We can add/remove functions (from Logger interface) to/from this class easily according to our needs in the future.

### How to log Events
If you want to log events in your class, simply import logger.Log into your class:

` import logger.Log;`

and then use Log as if it were an instance of [Logger](https://www.slf4j.org/api/org/slf4j/Logger.html). For example:
```
Log.debug("debug_msg");
Log.error("error_msg");
Log.info("info_msg");
Log.trace("trace_msg");
Log.warn("warning_msg");
```