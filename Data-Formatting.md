## In what format does our data need to be presented to our visualization?

In our case, in order to visualize call hierarchy we need the user to define a 'root' method. We could default this to an arbitrary main() method, or let the user choose out of the extracted methods.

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
Very intuitive, easily accessible, data structure.

#### Cons
When a method is called by multiple (let's say five) other methods, there are multiple (five) copies of the attributes 

