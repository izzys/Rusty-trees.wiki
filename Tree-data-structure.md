Trees  organize data hierarchically as a non-linear data structure.

## terms

`nodes` - elements in the tree that contain data.

`parent/child` - the relation between the higher and lower nodes in the tree hierarchy.

`siblings` - all nodes that share the same parent node.

`leaf` - nodes that have no children.

`root` - the highest node in the hierarchy. the root node has no parent.

`ancestor/descendant` - nodes that have access to each other by traversing up/down the tree (such as grandparent/grandchild).

`depth` of node x - the number of edges in a path from root to node x. The depth of the root node is 0.

`height` of node x - the number of edges in the longest path from node x to a leaf node. The height of leaf nodes is 0. The height of the root is the height of the tree. The height of an empty tree is −1.

`degree` - the number of children for a given node.

`width` - The number of nodes in a level.

`breadth` - The number of leaves in a tree.

## rules

* Tree links are *one-directional*. We can only go down the hierarchy of a tree (from parent to child).
* Trees are *recursive data structures*. We can make sub-trees from an existing tree, so that the tree root is linked to the roots of all its sub-trees.
* A tree with N nodes, has N-1 links/edges. Since each parent/child nodes must have only one link.
* A given node only contains the list of its children, but does not contain a reference to its parent.