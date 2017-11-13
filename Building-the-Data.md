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

My approach