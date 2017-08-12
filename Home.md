## What is NetHierarchy?
NetHierarchy is a library that contains classes that make managing hierarchies easier. Basic hierarchy properties are contained in a generic `Node<T>` class. Along with basic hierarchy functions, LINQ-like functions enable familiar searching of ancestors and descendants with predicates.

Please see the [[Quick Start]] guide to get started with NetHierarchy.

NetHierarchy is available on [Nuget](https://www.nuget.org/packages/NetHierarchy/).

NetHierarchy supports the following frameworks:
* .Net 4.5

## First Glance
A quick peek at what NetHierarchy can do:
```c#
var root = new Node<string>("Root");
var parent1 = new Node<string>("Parent #1");
var parent2 = new Node<string>("Parent #2");
var child = new Node<string>("Child");
root.AddChild(parent1);
root.AddChild(parent2);
parent1.AddChild(child);

var coolParents = child.ParentsWhere(x => x.Data.Contains("#1"));
```

NetHierarchy can also quickly convert a `Node<T>` into a `SerializableNode<T>` which is suitable for writing to XML and JSON:
```c#
var writeMe = (SerializableNode<string>)coolParents;
```
See the [[Serializable Nodes]] page for more information.

## Hierarchy Generation
NetHierarchy contains a powerful [[Hierarchy Builder]] class that can automatically generate hierarchies from a collection of objects with one method call. The HierarchyBuilder class is very flexible, where simple or complex values can mark parent-child relationships. 

```c#
var funnyCollection = new List<FunnyStuff>
{
    new FunnyStuff { A = 3, B = 10, C = 'A', Parent = -2 },
    new FunnyStuff { A = 12, B = 4508, C = '@', Parent = (3 ^ 10 ^ 'A') },
    new FunnyStuff {A = 44, B = 123, C = 'e', Parent = (3 ^ 10 ^ 'A')  }
};

//Build a hierarchy using a hashing function for the primary key (second parameter).
Node<FunnyStuff> uhh = HierarchyBuilder.GenerateHierarchy(funnyCollection, x => (x.A ^ x.B ^ x.C), x => x.Parent, -2);
```

See the [[Hierarchy Builder]] page for more information.

