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
Very intuitive, easily accessible data structure.

#### Cons
When a method is called by multiple (let's say five) other methods, there are multiple (five) copies of the attributes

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
    0: {
       'sig': 'TestClass.main',
        ...
       'callees': ['TestClass.exec'] 
    },
    1: {
       'sig': 'TestClass.exec',
        ...
       'callees': [ ... ] 
    },
   ...
}
```

#### Pros
Not very intuitive or easily accessible data structure.

#### Cons
Minimizes space.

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
    0: {
       'sig': 'TestClass.main',
        ...
       'callees': ['TestClass.exec'] 
    },
    1: {
       'sig': 'TestClass.exec',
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
0, 0
0.1, 1
0.2, 1
0.1.3, 3
```

In this example, we would have a duplicate method call on the second-level of the hierarchy with node '0.1' and '0.2' both referencing node '1' in the dictionary. 