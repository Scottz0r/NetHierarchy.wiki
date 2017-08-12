## Auto Building Hierarchies
NetHierarchy features a `HierarchyBuilder` class that an automatically generates one or more root `Node<T>`. The primary key and parent key are specified using generic function so that simple or complex keys can be used to generate a hierarchy. The hierarchy builder is quick, being able to generate a hierarchy of 1 million records, using integer primary and parent keys, in about a second.

The `HierarchyBuilder` class has two main functions that build hierarchies depending on how many root nodes are expected. Both the `GenerateHierarchy` and `GenerateHierarchies` methods use the same parameters and generic type parameters.

## Inputs
The generic types for this function are:
* `T` - The type of the input collection. This must be a class.
* `TKey` - The type of the primary key and parent key identifiers. This can be a simple value type or a complex class.

The parameters are:
* A `Collection<T>` (where T is a class)
* A `Func<T, TKey>` that returns a primary key
* A `Func<T, TKey>` that returns the parent key
* (optional) A `TKey` value used to mark a root node. When not specified, `default(TKey)` is used.

## Outputs
The `GenerateHierarchy` method will output a single root node.
The 'GenerateHierarchies` method will output an `Ienumerable<Node<T>>` collection of root nodes.'

## Exceptions
Both single-root and multi-root methods will throw a `HierarchyBuilderException` if no root nodes are found. 
The `GenerateHierarchy` method will throw a `HierarchyBuilderException` if more than one root node is found.

## Examples
### Simple Single Root Node
Building a single root node with simple keys is straight-forward. The following example will build a single root node using the `EmployeeId` field as a primary key and the `BossId` field as the parent key.
```c#
var org = new List<Employee>
{
    new Employee(1, null, "Bossman"),
    new Employee(2, 1, "Bill Lumberg"),
    new Employee(3, 2, "Michael Bolton"),
    new Employee(4, 2, "Peter")
};

Node<Employee> tree = HierarchyBuilder.GenerateHierarchy(org, x => x.EmployeeId, x => x.BossId);
```

### Multiple Root Nodes
Building a collection of multiple root nodes is just as easy as building a single root node. The following example shows how to generate a collection of root nodes using the `GenerateHierarchies` method. The keys for the example `Cat` object are Guids, where an `Guid.Empty` value marks a root node.
```c#
var Kuro = new Cat(Guid.NewGuid(), Guid.Empty, "Kuro");
var Amber = new Cat(Guid.NewGuid(), Kuro.CatId, "Amber");
var Tippy = new Cat(Guid.NewGuid(), Guid.Empty, "Tippy");

Cat[] cats = new []{ Kuro, Amber, Tippy };

IEnumerable<Node<Cat>> kittyTree = HierarchyBuilder.GenerateHierarchies(cats, x => x.CatId, x => x.ParentCatId, Guid.Empty);
```

### Complex Keys
The generic `Func<T, TKey>` parameters can specify simple field values, or complex functions that generate a unique key. The following example uses a simple XOR hashing function to generate a primary keys for a complex object. The parent key is an integer that is the result of the hashing function. A value of -2 marks a data point as being a root node.
```c#
var funnyCollection = new List<FunnyStuff>
{
    new FunnyStuff { A = 3, B = 10, C = 'A', Parent = -2 },
    new FunnyStuff { A = 12, B = 4508, C = '@', Parent = (3 ^ 10 ^ 'A') },
    new FunnyStuff {A = 44, B = 123, C = 'e', Parent = (3 ^ 10 ^ 'A')  }
};

Node<FunnyStuff> uhh = HierarchyBuilder.GenerateHierarchy(funnyCollection, x => (x.A ^ x.B ^ x.C), x => x.Parent, -2);
```

Additional examples can be found in the source. Check out the `HierarchyBuilder_Tests` class in the NetHierarchyTests project for more examples. 