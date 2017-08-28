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

## Output
Array of 'Class' objects holding methods, holding callees.

### JSON Format
`
   [ 
      {
        "name": "RandomNumber",
        "file": "RandomNumber.java",
        "methods": [
          {
            "name": "RandomNumber",
            "returnType": "(constructor)",
            "args": [],
            "callees": [],
            "attributes": {
              "visibility": "public",
              "abstract": false,
              "static": false,
              "final": false,
              "native": false,
              "strictfp": false,
              "synchronized": false
            }
          },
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
        ]
      },
      ...
   ]
'
<br/>

# Javap Output

### Classes

    public class **Class** {
        ...
    }
        
### Nested/Anonymous Classes

* Nested (named) classes should compile as: 'OuterClass$InnerClass.class'.

* Anonymous classes will compile as: 'OuterClass$XXX.class' where XXX is a positive integer.

* When processing each class in the selected directory, if a '$' character is present, it must be an inner class.


## Methods

    ?public/private? ?static? ?final? **return-type/void** **name**(?int, java.lang.String, ...?);


## Instance Variables (Optional)

    ?public/private? ?static? ?final? **type** **name**;

<br/>

# Progress