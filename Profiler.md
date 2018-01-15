# Profiler 
**Redesigned [Hierarchy Parser](https://github.com/brianbushree/pillars/wiki/hierarchy-parser)**

**Eliminated need for [Call-Hierarchy-Printer](https://github.com/brianbushree/pillars/wiki/call-hierarchy-printer)**

## What?

I replaced the Hierarchy Parser with a simple Profiler. This profiler utilizes [Javassist](http://jboss-javassist.github.io/javassist/) byte-code injection at runtime instead of [Call-Hierarchy-Printer](https://github.com/brianbushree/pillars/wiki/call-hierarchy-printer). 
 

## Why?

This way, instead of the data representing all possible method calls of inside a given method, we can visualize the actual call-hierarchy path of a specific execution. In addition, the Profiler allows us to time each method, adding a new dimension to our data.

## How?

### Threads!
In multithreaded java code, new threads are executing simultaneously. To account for this, we need to be able to log multiple different events at once. Therefore we need an logger instance for each thread. In addition, we can create a new file for each logger. In this case, the only thing that would need to be synchronized is the data structure holding the instances.

### Profile Logger
Using a sort-of singleton design pattern, we can have use a synchronized Map<Long,ProfileLogger> representing an single instance per thread. Therefore calling getInstance() would return the appropriate instance of the logger and by extension the appropriate log file.

### Javaagent Transformations
Given an (uber)JAR file, and the names of the package(s) to track (not including 'java'), using a javaagent and javassist we can, at runtime, transform Class files. Using this technique, and javassist's CtMethod.insertBefore() & CtMethod.insertAfter() we can simply use System.nanoTime() to time each method and log each call in the appropriate file.




