# Profiler 
**Redesigned [Hierarchy Parser](https://github.com/brianbushree/pillars/wiki/hierarchy-parser)** to Profiler

**Eliminated need for [Call-Hierarchy-Printer](https://github.com/brianbushree/pillars/wiki/call-hierarchy-printer)**

## What?

I replaced the Hierarchy Parser with a simple Profiler. This profiler utilizes [Javassist](http://jboss-javassist.github.io/javassist/) byte-code injection at runtime instead of [Call-Hierarchy-Printer](https://github.com/brianbushree/pillars/wiki/call-hierarchy-printer)**. 
 

## Why?

This way, instead of the data representing all possible method calls of inside a given method, we can visualize the actual call-hierarchy path of a specific execution. In addition, the Profiler allows us to time each method, adding a new dimension to our data.

## How?

### Javaagent Transformations
Given a (uber)JAR file, and the names of the package(s) to track (not including 'java'), using a javaagent we can, at runtime, transform Class files. Using this technique, and the CtMethod.insertBefore() & CtMethod.insertAfter() we can simply using System.nanoTime() to time each method. 


