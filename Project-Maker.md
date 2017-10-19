# Purpose/Goal
Ask for all necessary input before running the rest of the application.

Then, store the actual project data inside this project object.

# Input/Output

## Input

### Classes Dir
Here, we need a classes dir to hand to our Javap-Parser. This directory should contain (or recursively contain) all of the '.class' files that the user wants to analyze. We should use a 'select directory(s)' prompt to ask from the user.

### SRC Dir
Here, we need a src dir to hand to CHP. This directory should contain (or recursively contain) all of the '.java' files that the user wants to analyze. We should use a 'select directory(s)' prompt to ask from the user.

### Classpath
For a user to enter/select a classpath, we should give them three options:

1. Use default
    * use the path of the directory which contains the class file(s)
2. Select each dependency
    * Let the user select all paths needed for a classpath using a select file/dir(s) prompt.
    * Build a classpath string with format: "file1:file2:dir".
3. Build classpath file (for Maven/Gradle)
    * **Either instruct to build/select classpath file OR ask for root directory of their project to run it for them:**
        * Maven:
          * Run this twice from root of maven project (next to pom.xml) (once to download dependencies, once to write classpath):
          ```
          mvn dependency:build-classpath | grep -v "^\[.*\].*" | tr '\n' ':' > this.classpath
          ```
          * **TODO:** avoid calling twice. Instead find command to pull dependencies.
        * **TODO:** Gradle:
            * Add this to build.gradle:
            ```
             task showClasspath << {
                it.println sourceSets.main.runtimeClasspath.collect { it.absolutePath }.join(':')
             }
            ```

            and run

            ```
             gradle -q showClasspath > this.classpath
            ```
    * Read contents of file to classpath string to avoid special casing '--classpath-file' flag

## Output

**Project JSON:**

```
{
  'classes': '/Users/user/test/target',
  'src': '/Users/user/test/src',
  'classpath': '/Users/user/libs/junit.jar:/Users/user/test/target',
  'data':
    [
      {
        "file": "/Users/brianbush/Desktop/lab3 test/RandomNumber.class",
        "filebase": "RandomNumber.class",
        "src": "RandomNumber.java",
        "name": "test.RandomNumber",
        "package": "test",
        "attributes": {
          "visibility": "public",
          "abstract": false,
          "final": false,
          "strictfp": false,
          "interface": false
        },
        "methods": [
          {
            "name": "randomInt",
            "returnType": "int",
            "args": [
              "int",
              "int"
            ],
            "callees": [],
            "attributes": {
              "visibility": "public",
              "abstract": false,
              "static": true,
              "final": false,
              "native": false,
              "strictfp": false,
              "synchronized": false
            }
          }
        ],
        "subclasses": [
           ...
        ]
      },
      ...
    ]
}
```