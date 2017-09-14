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

## Output
Fill JSON class objects with method callees array. Each method should display in the order that it was printed. (duplicates?)