## What is the 'root'?

In our case, in order to visualize call hierarchy we need the user to define a 'root' method to examine. We could default this to an arbitrary main() method, or let the user choose out of the extracted methods.

## What format should our data be in?

### Idea1:
```
{
    'sig': 'TestClass.main',
     ...
    'callees': [
        {
            'sig': 'TestClass.exec'
             ...
            'callees' : [
              ...
            ]
        }
    ]
}
```

#### Pros
* Very intuitive, easily accessible data structure.

#### Cons
* When a method is called by multiple (let's say five) other methods, there are multiple (five) copies of the attributes

### Idea2:
Here is our hierarchy:
```
{
    'ref': 0,
    'callees': [
        {
            'ref': 1,
            'callees': [ ... ]
        },
       ...
    ]
}
```

Here is our data-map:
```
{
    key0: {
       'sig': 'TestClass.main',
        ...
       'callees': ['TestClass.exec'] 
    },
    key1: {
       'sig': 'TestClass.exec',
        ...
       'callees': [ ... ] 
    },
   ...
}
```

#### Pros
* Minimizes space. Each method object is only stored in one location. 

#### Cons
* Multiple data files.
* The data must be de-referenced from the map.

## D3 Stratify Format
This some sample data that can be handed to [d3.stratify()](https://github.com/d3/d3-hierarchy/blob/master/README.md#stratify):

```
id, value
root, 0
root.a, 1
root.b, 1
root.a.c, 2
root.b.d, 2
```

and parsed using:
```
// setup hierarchy format
var stratify = d3.stratify()
  .id(function(d) { return d.id; })
  .parentId(function(d) {
    return d.id.substring(0, d.id.lastIndexOf("."));
  });

// convert csv into hierarchy
var root = stratify(data);
```

### Problem
[d3.stratify()](https://github.com/d3/d3-hierarchy/blob/master/README.md#stratify) requires that all ids be unique. Our data, however, can have duplicate method calls on the same level. This requires a slightly less straightforward approach.

### My approach
Using the proposed dictionary we can reference each method with an index. 

Our data-map:
```
{
    'TestClass.main(String[])': {
       'sig': 'TestClass.main(String[])',
        ...
       'callees': ['TestClass.exec()', 'TestClass.exec()', 'TestClass.wait()'] 
    },
    'TestClass.exec()': {
       'sig': 'TestClass.exec()',
        ...
       'callees': [ ... ] 
    },
    'TestClass.wait()': {
       'sig': 'TestClass.wait()',
        ...
       'callees': [ ... ] 
    },
   ...
}
```

Then, we can arbitrarily use the id to describe the position in the table and use the 'ref' value to reference the corresponding method in the data-map. Notice, we are simply incrementing the id value as we add a node and placing using the prefix.

Our hierarchy:
```
id, ref
0, 'TestClass.main(String[])'
0.1, 'TestClass.exec()'
0.2, 'TestClass.exec()'
0.3, 'TestClass.wait()'
```

In this example, we would have a duplicate method call on the second-level of the hierarchy with node '0.1' and '0.2' both referencing node '1' in the dictionary. 

## Build once, or rebuild?
We have two options. Build the hierarchy data: 
* once before entering the visualization
or
* each time the user selects a new root that is higher in the tree (lower root can use same data)

### One time
This requires taking a slightly different approach with our hierarchy data...

To assume that our user can choose any of our methods, let's say node 0 (our root), is a only placeholder. From this node, we would have as many children as total methods.

Translated, our data from above would look something like this:
```
id, ref
0, null
0.1, 'TestClass.main(String[])'
0.1.2, 'TestClass.exec()'
0.1.3, 'TestClass.exec()'
0.1.4, 'TestClass.wait()'
```

#### Pros
* The visualization does not need to rebuild on any interaction.
#### Cons
* This will increase the size of the data. This causes stress on the browser.

### Rebuild
Each time the user selects a root that is higher in the tree than the current root, we would rebuild the dataset from our loaded project. 

#### Pros
* Keeps the data relatively light-weight

#### Cons
* Puts stress on the desktop-app
* Requires IPC to send data
* Must re-render the visualization