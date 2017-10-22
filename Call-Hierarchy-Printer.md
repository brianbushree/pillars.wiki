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