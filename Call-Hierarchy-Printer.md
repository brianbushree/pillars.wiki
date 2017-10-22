# [ORIGINAL REPO](https://github.com/pbadenski/call-hierarchy-printer)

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