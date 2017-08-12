## Creating Nodes
NetHierarchy uses a generic `Node<T>` class to create points in a hierarchy. To create the root node of the hierarchy, create a new Node\<T\>:

````c#
Node<string> root = new Node<string>("This is the root.");
````

`Node<T>` have the following properties:
* Data - The value of the Node. Can be set at any time.
* Children - A Collection of `Node<T>` that are child nodes to the node.
* Parent - A reference to the parent `Node<T>` of the node.
* IsRoot - A Boolean indicating if a node is considered a root node. A root node is defined by having no parents.
* IsLeaf - A Boolean indicating if a node is a leaf-node. Leaf-nodes have no children.

To add children to the node, use the AddChild function:

````c#
var child = new Node<string>("This is a child.");
root.AddChild(child);
````

When `AddChild(Node<T>)` is used, the child node will get its `Parent` property set. Alternatively, a node can be added directly to a Node's `Children` property; however, the child node's `Parent` property will not be assigned. If you are concerned about circular dependencies and serialization, please check out the [[Serializable Nodes]] page, and how to convert between `Node<T>` and `SerializableNode<T>`.

## Family Trees
You can easily return the descendants and ancestors of a `Node<T>`. Please note that a `Node<T>` is considered a descendant of itself, therefore calling `node.GetDescendants()` on a leaf-level node (a node with no children) will return a collection containing only itself.

To get an Enumerable collection of all of a node's parents, use the GetAncestors() method:
```c#
var grandparent = new Node<Person>();
var parent = new Node<Person>();
var child = new Node<Person>();
grandparent.AddChild(parent);
parent.AddChild(child);

//Will contain parent and grandparent.
var ancestors = child.GetAncestors();
```

To get an Enumerable of a node's descendants, use the GetDescendants() method:
```c#
var grandparent = new Node<uint>(1);
var parent = new Node<uint>(2);
var child = new Node<uint>(3);
grandparent.AddChild(parent);
parent.AddChild(child);

//Will contain parent(Data = 2) and child (Data = 3).
//Remember: A node is always an Descendant of itself.
var ancestors = parent.GetDescendants();
```
## Searching the Hierarchy
NetHierarchy provides some LINQ-like functions that traverse down and up Nodes. The following functions are available on both Descendants and Parents:
* Where
* Any
* Contains

These functions are prefixed with Descendants or Parents. A "where" function on the descendants of a `Node<T>` would be called like the following:
```c#
var root = new Node<int>(123);
var child = new Node<int>(42);
var grandchild = new Node<int>(1337);
root.AddChild(child);
child.AddChild(grandchild);

var result = child.DescendantsWhere(x => x.Data >= 42);
```

The Descendants of the LINQ-link functions treat a node as a descendant of itself. Because of this rule, an empty parameter DescendantsAny() function has been omitted because it will always be true.

Non-related parents will **not** be searched in the LINQ-like functions. The below example shows how only direct ancestors are returned:
```c#
var root = new Node<string>("Root");
var parent1 = new Node<string>("Parent #1");
var parent2 = new Node<string>("Parent #2");
var child = new Node<string>("Child");
root.AddChild(parent1);
root.AddChild(parent2);
parent1.AddChild(child);

//Will contain only "Parent #1".
var coolParents = child.ParentsWhere(x => x.Data.Contains("Parent"));
```