# Goal

## Objective
Find all classes/methods associated with a given directory/Java-Project

## Purpose
To run the call-heirarchy of each method in the project, you must first know the names of each method.

## Method
For each '.class' file found in the given directory, run 'javap FileName' and using regex extract each classes' method signatures and (optionally) any static/instance variables.  
<br/>

# Input/Output

## Input
A directory, which should contain (or recursively contain) '.class' file(s).

This directory will be located in our project JSON's 'classes' attr.

## Output
Array of 'Class' objects holding subclasses and methods, holding callees.

This object will be returned into our project JSON's 'data' attr.

### JSON Format
```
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
```
<br/>

# Javap Output

Example output:
```
Compiled from "ArrayOperations.java"
public class ArrayOperations extends Parent implements Test {
  ArrayOperations();
  public void test();
  public static void main(java.lang.String[]);
  private static int findMax(int[], int);
  private static int findMin(int[], int);
  private static int findSum(int[]);
  private static float findAvg(int[]);
  private static int[] reverseArray(int[]);
  static final int[] makeOccurArray(int[], int, int);
  static int[] makeRandomArray(int, int, int);
  private static void printArray(int[]);
  private static void printOccurArray(int[], int, int);
}
```

***[Java keywords](https://en.wikipedia.org/wiki/List_of_Java_keywords)***

### Classes

    public class **Class** {
        ...
    }
        
### Nested/Anonymous Classes

* Nested (named) classes should compile as: 'OuterClass$InnerClass.class'.

* Anonymous classes will compile as: 'OuterClass$XXX.class' where XXX is a positive integer.

* When processing each class in the selected directory, if a '$' character is present, it must be an inner class.

* Place inner classes inside of each classes' subclasses array.


## Methods

    ?public/private? ?static? ?final? **return-type/void** **name**(?int, java.lang.String, ...?);


## Instance Variables (Optional)

    ?public/private? ?static? ?final? **type** **name**;

<br/>

# Regular Expressions

## Filename
```
/^Compiled from \"(.*)\"$/gm
```

## Classes
```
/(?:^\s*)(?:(public|private)\s)?(?:(abstract)\s)?(?:(final)\s)?(?:(strictfp)\s)?(class|interface)\s(\S+(?:<.*?>)?)\s(?:extends\s(\S+(?:<.*?>)?)\s)?(?:implements\s(\S+(?:<.*?>)?)\s)?{$/gm
```

## Methods
```
/(?:^\s*)(?:(public|protected|private)\s)?(?:(abstract)\s)?(?:(static)\s)?(?:(final)\s)?(?:(native)\s)?(?:(strictfp)\s)?(?:(synchronized)\s)?(?:(\S+(?:\[\])?)\s)?(\w+)\((.*)\).*;$/gm
```