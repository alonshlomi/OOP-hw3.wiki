# Robot class 

This class represents a robot in 'The Maze Of Waze' game, which holds data coming from the game server.

Object variables:

* _int _id_: holds the robot's ID.
* _double _speed_: holds the robot's speed
* _int _src_: the source node the robot is coming from.
* _int _dest_: the destination node the robot is going to.
* _Point3D _pos_: the robot's position on the graph.

### Constructors and methods implemented: 
* _**public Robot()**_: empty constructor.
* _**public Robot(String json)**_: initiate a robot from json.
* _**public int getID()**_: returns the ID of the robot.
* _**public Point3D getLocation()**_: returns the location of the robot on the graph.
* _**public int getSrc()**_: returns the source node of the robot.
* _**public int getDest()**_: returns the destination node of the robot.
* _**public double getSpeed()**_: returns the current speed of the robot.
* _**public String toString()**_: toString.
* _**public boolean equals(Object obj)**_: equals by robot id.

#### Example:
```java
String s = "{\"Robot\":{\"id\":1,\"value\":97.5,\"src\":4,\"dest\":3,\"speed\":5.0,\"pos\":\"628.14,430.235,0.0\"}}";
Robot r = new Robot(s);
```

