# Goal

## Objective
Parse output of call-hierarchy-printer, finding the callees of each method found.

## Purpose
To create hierarchy data from given classes and Javap data.

## Method
For each method in each class, run call-hierarchy-printer and parse the output into the JSON object.

<br/>

# Call-hierarchy-printer Notes

To execute:
```
java -jar "<CHP_JAR>" -m <METHOD> -s "<SRC_DIRS>" -c "<CLASSPATH>"
```
## Format
* **CHP_JAR** - app/hierarchy-parser/org.chp-1.0.jar
* **METHOD** - example: test.ArrayOperations.main
* **SRC_DIRS** - directories separated by spaces (NOTE: if space is present in path, replace with '\ ')
* **CLASSPATH** - paths separated by ':' character (NOTE: each dir in classpath must only contain '.class' files)

<br/>
# Input/Output

## Input
JSON class objects from Javap-Parser.

## Output
Fill JSON class objects with method callees array. Each method should display in the order that it was printed. (duplicates?)