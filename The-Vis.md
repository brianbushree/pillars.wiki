## General Ideas
* use a focused/scoped approach for displaying the methods
  - This allows a user to (instead of viewing every possible method), select a specific method for a root node of the visualization.
  - This happens before the visualization data is built. To change root a user must exit the visualization.
* allow users to interactively traverse down/up the hierarchy tree by click
  - This should be as seamless to the user as possible.
  - When a user clicks on a child node, we focus on that node as the new root.
  - When a user clicks on the root node, we have two options:
     **1. traverse upward one level -- That is, make the new root our current root's parent.**
     2. traverse directly back to where they were before the click

## Shape

### Traditional Straight or Dendrogram?