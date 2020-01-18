# AutoGame class 
This class is the auto-play thread implements a basic algorithim for collection fruits.  
Exteneds _Thread_ class.  

Object variables:
* _GameArena arena_: the game board to be played.
* _Graph_Algo g_algo_: graph_algo for shortest path method.
* _Hashtable<Integer, List<node_data>> paths_: auxiliary hashtable for robots' paths.

### Constructors and methods implemented: 
* _**public AutoGame(GameArena arena)**_: constructor initiate the arena to be played in.
* _**public void run()**_: thread that moving the robots while game is running.
* _**private void initPaths()**_: initiate the first paths to the robots.
* _**public int nextNode(int robot_id)**_: algorithm that choose the next node for given robot.

#### Example:
```java
GameArena arena = new GameArena(2); // initiate scenario 2
AutoGame auto = new AutoGame(arena); // initiate auto player for scenario 2
auto.start(); // start thread
```

