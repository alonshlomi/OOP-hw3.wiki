# GameArena class  

 This class represents the 'game board' which going to be draw in our game. 

Object variables:
* _game_service game_: server object.
* _graph game_graph_: the weighted graph of the game.
* _ArrayList<Fruit> fruits_: list of fruits of the game.
* _Hashtable<Integer, Robot> robots_: hashtable holds the robots of the game by ID.
* _KML_Logger kml_: KML object
* _double maxX, minX, maxY, minY_: graph parameters for scaling.
* _int num_of_robots_: num of robots.

### Constructors and methods implemented: 
* _**public GameArena()**_: empty constructor.
* _**public GameArena(int scenario)**_: initiate the game board of given scenario.(0-23)
* _**private void initFruits()**_: initiate the fruits given from the server.
* _**private void initRobots()**_: initiate the robots given from the server.
* _**private void setEdgeToFruits(Fruit fruit)**_: fit an edge to given fruit by location.
* _**private int robotsNum()**_: returns the num of robots in this scenario.
* _**private void setRobotsPositions()**_: initiate starting position, near the highest value fruits. (strategic decision)  
* _**private void setScaleParameters()**_: initiate min/max X's and Y's for scaling.
* _**private void addNodesToKML()**_: adding placemarks on nodes positions.
* _**public void update()**_: re-initiate the fruits and robots from the server and updates the lists.
* _**public int getRobotFromCoordinates(double x, double y)**_: returns id of a robot which is approximately places in (x,y) coordinates.
* _**public game_service getGame()**_: returns the game object.
* _**public ArrayList<Fruit> getFruits()**_: returns arraylist of fruits.
* _**public Hashtable<Integer, Robot> getRobots()**_: returns hashtable of robots.
* _**public graph getGraph()**_: returns the graph of this scenario.

#### Example:
```java
GameArena arena = new GameArena(2); // initiate scenario number 2
```