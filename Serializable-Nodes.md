# Serializable Nodes
## Issues with Serialization
The `Node<T>` class has an issue when it comes to serialization. A self referencing loop is created when AddChild() is called. Because of this reference loop, serializers will fail. The following example will cause an error when attempting to serialize with JSON.net:

````
var parent = new Node<string>("Parent");
var child = new Node<string>("Child");
parent.AddChild(child);

//This will throw a JsonSerializationException with the following message:
//Self referencing loop detected for property 'Parent' with type 'NetHierarchy.Node`1[System.String]'. Path 'Children[0]'.
var json = JsonConvert.SerializeObject(parent);
````

## NetHierarchy.Serialization
The `NetHierarchy.Serialization` namespace contains a `SerializableNode<T>` class which solves the serialization issue. This class is a stripped-down class that does not have a circular reference. Because the `Parent` property is not present, a `SerializableNode<T>` can be serialized without error. The following example will serialize successfully:

````
var parent = new SerializableNode<string>("Parent");
var child = new SerializableNode<string>("Child");
parent.AddChild(child);

//This will now work.
var json = JsonConvert.SerializeObject(parent);
````

The JSON returned from the above example is valid:
````
{"Data":"Parent","Children":[{"Data":"Child","Children":[]}]}
````

## Converting between Node and SerializableNode
Node and SerializableNode have user-defined explicit casts that can convert between the two node types. A cast can be done by an explicit cast, or by calling the `AsSerializable()` or `AsNode()` methods. The following show both methods of casting:

````
var parent = new Node<string>("Foo");
var child = new Node<string>("Bar");
parent.AddChild(child);

var serializable = parent.AsSerializable();
var alsoSerializable = (SerializableNode<string>)parent;

//These will return the same JSON string.
var json = JsonConvert.SerializeObject(serializable);
var alsoJson = JsonConvert.SerializeObject(alsoSerializable);
````

When a SerializableNode is converted into a Node, the hierarchy will be traversed, and the `Parent` property will be set. When deserializing a hierarchy, the data should be first deserialized into a `SerializableNode<T>` and then cast into a `Node<T>`. The following example shows this process:

````
var json = "{\"Data\":\"Foo\",\"Children\":[{\"Data\":\"Bar\",\"Children\":[]}]}";

var deserialized = JsonConvert.DeserializeObject<SerializableNode<string>>(json);
var fooBar = deserialized.AsNode();
````