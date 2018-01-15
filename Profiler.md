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

## Log Output

### Filenames
Filenames are named based on their thread-id. Loggers will always write to 'logger_profiler.out.$TID$'.

### Thread.start()
Java allows us to start a thread using a instance call to Thread.start(). To include this call in the data, we must special case and specifically look for this java method. In the output, instead of including a time for this method's completion, let's just use a TID.

So, in our final data format, we can treat Thread.start() similar to a method; having children calls. The only difference is, the child of a Thread.start() call will be located in a different file. 

Since java's main thread always starts at thread-id 1, we will always start with 'logger_profiler.out.1'.

Here's example output of a simple multithreaded program:

**logger_profiler.out.1:**

```
test.ArrayOperations.main(java.lang.String[]) : start
	Thread.start() : start
	Thread.start() : 9
	Thread.start() : start
	Thread.start() : 10
	test.ArrayOperations.makeRandomArray(int,int,int) : start
		test.RandomNumber.randomInt(int,int) : start
		test.RandomNumber.randomInt(int,int) : 564179
		test.RandomNumber.randomInt(int,int) : start
		test.RandomNumber.randomInt(int,int) : 5625
		test.RandomNumber.randomInt(int,int) : start
		test.RandomNumber.randomInt(int,int) : 5377
		test.RandomNumber.randomInt(int,int) : start
		test.RandomNumber.randomInt(int,int) : 5205
		test.RandomNumber.randomInt(int,int) : start
	test.ArrayOperations.makeRandomArray(int,int,int) : 51936735
	test.GetInput.getInt(int) : start
	test.GetInput.getInt(int) : 3412711923
test.ArrayOperations.main(java.lang.String[]) : 3497701557
```

**logger_profiler.out.9:**

```
test.ArrayOperations$1.run() : start
	Thread.start() : start
	Thread.start() : 11
test.ArrayOperations$1.run() : 450360
```

**logger_profiler.out.10:**

```
test.ArrayOperations$2.run() : start
test.ArrayOperations$2.run() : 377778
```

**logger_profiler.out.11:**

```
test.ArrayOperations$1$1.run() : start
test.ArrayOperations$1$1.run() : 63604
```


