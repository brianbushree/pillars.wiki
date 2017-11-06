# [Original Repo](https://github.com/pbadenski/call-hierarchy-printer)

# My Edits

## SRC Directory Fix

When receiving SRC dir(s) from user-input, the original program split the input string by spaces. So, if your SRC directory contained a space, it would recognize it as two separate paths. 

Here is my fix:
```
private List<String> applySrcFix(List<String> sourceFolders) {
    ArrayList<String> newSrc = new ArrayList<String>();
    String last = "";

    for (String sourceFolder : sourceFolders) {
        if (sourceFolder.endsWith("\\")) {
            last += sourceFolder.substring(0, sourceFolder.length() - 1) + " ";
        } else {
            last += sourceFolder;
            newSrc.add(last);
            last = "";
        }
    }
    
    return newSrc;
}
```

## Port to Spoon(v5.9.0)

Since this program originally ran on Spoon(v2.3.1), it did not support Java 8.

Now, with some simple replacements it supports Java 8.

**Deprecated method:**
```
queueProcessingManager.process();
```

**Using v5.9.0:**
```
Timer t = new Timer("process");
queueProcessingManager.process(queueProcessingManager.getFactory().Package().getRootPackage().getPackages());
t.cancel();
```

## 'Class#method' to 'Class.method'

After porting to the newest version of Spoon, I noticed that it began using a '#' to indicate where the package name stops and the method name begins.

With the other regex already implemented, I decided to just run a simple replace:
```
executableReference.toString().replaceAll("#", ".");
```

## Support for Multiple Methods
I added support for multiple methods in a single execution using the "-M" flag:
```
java -jar "<CHP_JAR>" -M "<METHOD1> <METHOD2>" -s "<SRC_DIRS>" -c "<CLASSPATH>"
```

This essentially intercepts the program arguments, creates new String[](s) for necessary methods, and parses/runs each method as normal in the main(). 

### Runtime improvements
I was able to speed up the runtime of multiple method execution...

I tested the same method 4 times in an execution series...
```
$ time /bin/sh -c 'java -jar hierarchy-parser/org.chp-1.0.jar -m test.GetInput.getStr -s "/Users/user/Pillars/tests/lab3\ test" -c "/Users/user/Pillars/pillars/stor/lab3 test:";java -jar hierarchy-parser/org.chp-1.0.jar -m test.GetInput.getStr -s "/Users/user/Pillars/tests/lab3\ test" -c "/Users/user/Pillars/pillars/stor/lab3 test:";java -jar hierarchy-parser/org.chp-1.0.jar -m test.GetInput.getStr -s "/Users/user/Pillars/tests/lab3\ test" -c "/Users/user/Pillars/pillars/stor/lab3 test:";java -jar hierarchy-parser/org.chp-1.0.jar -m test.GetInput.getStr -s "/Users/user/Pillars/tests/lab3\ test" -c "/Users/user/Pillars/pillars/stor/lab3 test:"'
Method call hierarchy callees of test.GetInput.getStr()
	java.util.Scanner.Scanner(java.io.InputStream)
	java.util.Scanner.nextLine()
	java.lang.String.length()
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine()

...

real	0m4.026s
user	0m7.114s
sys	0m0.557s
```

Then, with the new "-M" feature...
```
$ time java -jar hierarchy-parser/org.chp-1.0.jar -M "test.GetInput.getStr test.GetInput.getStr test.GetInput.getStr test.GetInput.getStr" -s "/Users/user/Pillars/tests/lab3\ test" -c "/Users/user/Pillars/pillars/stor/lab3 test:"
Method call hierarchy callees of test.GetInput.getStr()
	java.util.Scanner.Scanner(java.io.InputStream)
	java.util.Scanner.nextLine()
	java.lang.String.length()
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine()

...

real	0m1.599s
user	0m3.614s
sys	0m0.233s
```

It seems to have increased runtime by a factor of ~2. Since the actual java code isn't much different, this acceleration is probably due to the overhead of creating multiple JVMs.
