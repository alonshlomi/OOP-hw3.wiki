# Fruit class

This class represents a single fruit initialized from the server.  

Object variables:
* _Point3D _pos_: the fruit position on the graph.
* _double _value_: the fruit value.
* _int _type_: the fruit type. (1 or -1)
* _edge_data _edge_: edge the fruit is sitting on.

### Constructors and methods implemented: 
* _**public Fruit()**_: empty constructor.
* _**public Fruit(String jsonSTR)**_: initiate Fruit from a JSON string.
* _**public int getType()**_: returns the type of the fruit, can be 1 or -1.
* _**public Point3D getLocation()**_: returns the position of the fruit on the graph.
* _**public double getValue()**_: returns the value of the fruit.
* _**public edge_data getEdge()**_: returns the edge which this fruit is sitting on.
* _**public void setEdge(edge_data e)**_: set edge to this fruit.
* _**public boolean equals(Object obj)**_: equals by position, returns true if and only if obj has the same position.

#### Example:
```java
String s = "{\"Fruit\":{\"value\":12.882602416683653,\"type\":-1,\"pos\":\"3.540871211267338,351.21254547257587,0.0\"}}";
Fruit f = new Fruit(s);
```