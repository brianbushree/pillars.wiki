## General Ideas

* allow users to interactively traverse down/up the hierarchy tree by click
  - This should be as seamless to the user as possible.
  - When a user clicks on a child node, we focus on that node as the new root.
  - When a user clicks on the root node, we have two options:
     1. **traverse upward one level -- That is, make the new root our current root's parent.**
     2. traverse directly back to where they were before the click

## Scoping
Visualizing our data with an arbitrary root node with connections to every method doesn't tell us much...

Instead, we can use a focused/scoped approach for displaying sections of our data...

Scope by:
* **Method:**
  - This allows a user to (instead of viewing every possible method), select a specific method for a root node of the visualization.
  - This happens before the visualization data is built. To change root a user must exit the visualization.

* Class:
  - We could allow the user to select a specific class they would like to visualize.
  - This would allow a user to specifically visualize methods in a given Class.

## Orientation
We could decide to display our data horizontally (root on left) or vertically (root on top)...

I think that vertical makes the most sense because then our (implied) x-axis, time, is generally displayed from left to right.

## Traditional Straight or Dendrogram?
Dendrograms seems to be the cleanest/easiest to follow hierarchy data on a small scale. But, with a larger number of connections, the curvature of the lines seem like they would actually make the connections more difficult to follow. 

## Color
With each node, we can encode a color.

I think that the most useful/intuitive information to convey here would be the Class name. Then, with each node we can easily see the Classes it interacts with. This would lead to insights based on our project's design. We could easily see the 



## Shape
We could use the shape of the node to convey 
