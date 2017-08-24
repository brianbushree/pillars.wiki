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

    [
        {
            'class_name' : 'TestClass'
            'methods' : 
            [
                {
                    'name' : 'testMethod',
                    'static' : false/true,
                    'final' : false/true,
                    'arg_types': ['int', 'String', ... ],
                    'callees': [ 'TestClass.run', 'TestClass2.test', ... ]
                },
                {
                    'name' : 'testMethod2',
                    'static' : false/true,
                    'final' : false/true,
                    'arg_types': [],
                    'callees': [ 'TestClass.run' ]
                },
                ...
            ]
        },
        ...
    ]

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