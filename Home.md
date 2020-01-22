# The Maze of Waze  

![example](https://github.com/alonshlomi/OOP-hw3/blob/master/images/example.png)

The main purpose of this assignment is develop a logic to a game which in a group of robots need to collect fruits as many as possible on a wighted graph.  
To develop this game we used previous assignment. (More details about that assignment can be found  [here](https://github.com/alonshlomi/OOP-hw2) )  

_Addition of Ex4_:  
You can watch your own stats and other players' stats using MySQL database.

The package we added in this assignmen and we will explain in detail about is **gameClient** package.  
**gameClient** package contains to following classes:  
* _Fruit_ - which represents a single fruit in game.
* _Robot_ - which represents a single robot in game.
* _GameArena_ - which represents the 'game board' to be played on.
* _AutoGame_ - which represents the automatic player.
* _ClientThread_ - the main class which connect the other classes.
* _MyGameGUI_ - the GUI class which paint our 'game board'.
* _KML_Logger_ - the class that exports to KML file.
* _ServerDB_ - the class connected to data-base. (Added on Ex4)  

##### Libraries

* java-json.jar
* GameServer_v0.33.jar