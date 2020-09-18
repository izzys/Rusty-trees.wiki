A binary tree is a tree data structure in which each node has at most two children, which are referred to as the left child and the right child.

## properties

* each node contains 3 cell: the address of its left child, the address of its right child and the node data. for e.g.

> > > > `struct Node {`

> > > > `      int data;`

> > > > `      Node* left;`

> > > > `      Node* right;`

> > > > `};`