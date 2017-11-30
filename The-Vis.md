## Orientation
We could decide to display our data horizontally (root on left) or vertically (root on top)...

I think that vertical makes the most sense because then our (implied) x-axis, time, is generally displayed from left to right.

## Scoping
Visualizing our data with an arbitrary root node with connections to every method doesn't tell us much...

Instead, we can use a focused/scoped approach for displaying sections of our data...

Scope by:
* **Method:**
  - This allows a user to (instead of viewing every possible method), select a specific method for a root node of the visualization.

* Class:
  - We could allow the user to select a specific class they would like to visualize.
  - This would allow a user to specifically visualize methods in a given Class.

### When to build?
At the moment, scoping happens before the visualization data is built. So, to change scope, a user must exit/reenter the visualization.

This allows us to limit the data being passed into the actual visualization.

## Traversal
We should allow users to interactively traverse down/up the hierarchy tree by click.
  - This should be as seamless to the user as possible. (ie: don't rebuild the data each time)
  - When a user clicks on a child node, we focus on that node as the new root.
  - When a user clicks on the root node, we have two options:
     1. **traverse upward one level** -- That is, make the new root our current root's parent.
        - may be less intuitive to the user
        - more accurately conveys our data 
     2. traverse directly back to where they were located before the click
        - may be more intuitive to the user
        - less accurately conveys our data 

## Traditional Straight or Dendrogram?
Dendrograms seems to be the cleanest/easiest to follow hierarchy data on a small scale. But, with a larger number of connections, the curvature of the lines seem like they would actually make the connections more difficult to follow. 

## Color
With each node, we should encode color. Is this visualization, color plays a large roll so its value should be based on the project's goal. 

### Class
I think that the most insightful information to convey here would be the **Class name**.

Then, with each node we can easily see the Classes it interacts with. This would lead to insights based on our project's design. We could easily see how each method interacts with a subset of Classes.

## Shape
Potentially, we could use the shape of the node to convey its workload.

So, nodes performing more work could have a greater radius/size.

### What is 'work'?
* Work == Time ?
  - Well, ultimately, the best representation would be time spent in a method. (in milliseconds)
  - This is dynamic to runtime variables/environment. We don't have this data. (yet??)
* Recursive count of java calls?
  - This could be insightful information
  - But, one java call could potentially perform more 'work' than others
