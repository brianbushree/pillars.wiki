# Goal

## Objective
Parse output of call-hierarchy-printer, finding the callees of each method found.

## Purpose
To create hierarchy data from given classes and Javap data.

## Method
For each method in each class, run call-hierarchy-printer and parse the output into the JSON object.
<br/>

# Input/Output

## Input
JSON class objects from Javap-Parser.

### SRC Dir
Here, we need a src dir to hand to CHP. This directory should contain (or recursively contain) all of the '.java' files. We should use a 'select directory(s)' prompt to ask from the user.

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

Pass each method to call-hierarchy-printer to produce:

```
Method call hierarchy callees of test.ArrayOperations.main(java.lang.String[])
	test.ArrayOperations.makeRandomArray(int, int, int)
		test.RandomNumber.randomInt(int, int)
			java.util.Random.Random
			java.util.Random.nextInt(int)
	java.io.PrintStream.println(java.lang.String)
	java.io.PrintStream.print(java.lang.String)
	test.GetInput.getInt(int)
		java.util.Scanner.Scanner(java.io.InputStream)
		java.util.Scanner.nextLine
		java.lang.Integer.parseInt(java.lang.String)
		java.io.PrintStream.print(java.lang.String)
		java.util.Scanner.nextLine
		java.io.PrintStream.print(java.lang.String)
		java.util.Scanner.nextLine
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.findMax(int[], int)
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.findMin(int[], int)
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.findSum(int[])
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.findAvg(int[])
		test.ArrayOperations.findSum(int[])
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.printArray(int[])
		java.io.PrintStream.println
		java.io.PrintStream.print(java.lang.String)
	test.ArrayOperations.reverseArray(int[])
	java.io.PrintStream.println(java.lang.String)
	test.ArrayOperations.printArray(int[])
	test.ArrayOperations.makeOccurArray(int[], int, int)
	test.ArrayOperations.printOccurArray(int[], int, int)
		java.io.PrintStream.println(java.lang.String)
		java.io.PrintStream.print(java.lang.String)
	java.io.PrintStream.println(java.lang.String)
```

## Output
Fill JSON class objects with method callees array. Each method should display in the order that it was printed. (duplicates?)
<br/>

# call-hierarchy-printer

To execute:
```
java -jar "<CHP_JAR>" -m <METHOD> -s "<SRC_DIRS>" -c "<CLASSPATH>"
```
## Format
* **CHP_JAR** - app/hierarchy-parser/org.chp-1.0.jar
* **METHOD** - example: test.ArrayOperations.main
* **SRC_DIRS** - directories separated by spaces (NOTE: if space is present in path, replace with '\ ')
* **CLASSPATH** - paths separated by ':' character (NOTE: each dir in classpath must only contain '.class' files)
  - For each directory, we need to make a copy of each '.class' file and its directory structure.
  - Store in '$APP_PATH$/stor/baseDir/subDir/...'

<br/>

# Parsing CHP Ouput
To correctly parse CHP Output, we have to handle these things:

## Only direct callees
Avoid all lines that begin with more than one tab.

## Handle '.'
**CHP Output:**
```
java -jar "/Users/brianbush/Google Drive/WORK/Pillars/pillars/hierarchy-parser/org.chp-1.0.jar" -m test.GetInput.getCSVFile -s "/Users/brianbush/Desktop/lab3\ test" -c "/Users/brianbush/Google Drive/WORK/Pillars/pillars/stor/lab3 test:/Users/brianbush/Google Drive/WORK/Pillars/pillars/stor/lab3 test/test:"
Method call hierarchy callees of test.GetInput.getCSVFile(java.lang.String)
	java.io.PrintStream.println(java.lang.String)
	java.io.File.File(java.lang.String)
	.
	java.lang.Object.Object
	java.lang.String.toLowerCase
	java.lang.String.endsWith(java.lang.String)
	java.lang.String.endsWith(java.lang.String)
	java.io.File.listFiles(java.io.FilenameFilter)
	java.io.File.isDirectory
	java.io.PrintStream.println(java.lang.String)
	java.io.File.getPath
	java.io.PrintStream.print(java.lang.String)
	test.GetInput.getInt(int)
		java.util.Scanner.Scanner(java.io.InputStream)
		java.util.Scanner.nextLine
		java.lang.Integer.parseInt(java.lang.String)
		java.io.PrintStream.print(java.lang.String)
		java.util.Scanner.nextLine
		java.io.PrintStream.print(java.lang.String)
		java.util.Scanner.nextLine
[ '.', 'test.GetInput.getInt(int)' ]
```

**Java Method:**

```
public static File getCSVFile(String csvFormat) {
	System.out.println("\nPlease choose from one of the following text files:\n!!NOTE!! MUST BE IN THE FOLLOWING CSV FORMAT: " + csvFormat + "\n");

	File curDir = new File(".");

	// filter all non txt and csvs
	FilenameFilter filter = new FilenameFilter() {
		public boolean accept(File dir, String name) {
			String lowercaseName = name.toLowerCase();
			if (lowercaseName.endsWith(".txt") || lowercaseName.endsWith(".csv")) {
				return true;
			} else {
				return false;
			}
		}
	};

	// list files
	File[] files = curDir.listFiles(filter);
	for (int i = 1; i <= files.length; i++) {
		File file = files[i-1];
		if (!file.isDirectory()) {
			System.out.println(i + "\t" + file.getPath());
		} 
	}

	System.out.print("\nEnter choice: ");
	int choice = getInt(files.length);

	return files[choice-1];
}
```

Find out what '.' means...

Something to do with file names? I tried using the path "../" instead of ".", but it didn't change the output.

## Avoid 'java...'
Avoid all calls to java.

## Duplicate method names
CHP doesn't accept arguments with a method name so we need to filter using our method info.

I've added a signature to each method that will match CHP signatures. This will look like:

**no args:** ``package.class.method``

**with args** ``package.class.method(int arg1, int[] otherArgs, int size)``

```
Found 3 matching methods...

Method call hierarchy callees of test.GetInput.getInt
	java.util.Scanner.Scanner(java.io.InputStream)
	java.util.Scanner.nextLine
	java.lang.Integer.parseInt(java.lang.String)
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine

Method call hierarchy callees of test.GetInput.getInt(int)
	java.util.Scanner.Scanner(java.io.InputStream)
	java.util.Scanner.nextLine
	java.lang.Integer.parseInt(java.lang.String)
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine

Method call hierarchy callees of test.GetInput.getInt(int, int)
	java.util.Scanner.Scanner(java.io.InputStream)
	java.util.Scanner.nextLine
	java.lang.Integer.parseInt(java.lang.String)
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine
	java.io.PrintStream.print(java.lang.String)
	java.util.Scanner.nextLine
```

I was able to split the entire string by two newlines and process each method, looking for the entire signature followed by a newline. 

## Regular Expressions
**Direct callees & avoid java:** ``/^\t((?!java)\S*(?:\(.+\))?)$/gm``

**Direct callees & include java:** ``/^\t(\S*(?:\(.+\))?)$/gm``