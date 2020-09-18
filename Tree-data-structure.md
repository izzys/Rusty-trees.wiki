

## terms

`nodes` - elements in the tree that contain data.

`parent/child` - the relation between the higher and lower nodes in the tree hierarchy.

`siblings` - all nodes that share the same parent node.

`leaf` - nodes that have no children.

`root` - the highest node in the hierarchy. the root node has no parent.

`ancestor/descendant` - nodes that have access to each other by traversing up/down the tree (such as grandparent/grandchild).

## rules

* Tree links are *one-directional*. We can only go down the hierarchy of a tree (from parent to child).
* Trees are *recursive data structures*. We can make sub-trees from an existing tree, so that the tree root is linked to the roots of all its sub-trees.
* A tree with N nodes, has N-1 links/edges. Since each parent/child nodes must have only one link.