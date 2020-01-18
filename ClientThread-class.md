# ClientThread class

This is the main class.  
This class is attaching the arena to GUI and using the server in thread.  
Extends _Thread_ class.  

Object variables: 
* _MyGameGUI window_: GUI object.
* _GameArena arena_: arena object.
* _KML_Logger kml_: for exporting KML.

### Constructors and methods implemented: 
* _**public ClientThread()**_: constructor initiate the GUI and arena.
* _**public void run()**_: running the game in thread.
* _**private void KMLDialog()**_: KML dialog for the user to choose.
* _**private int getMoves()**_: returns the moves played in current game.
* _**private double getGrade()**_: returns the points earned in current game.
* _**private static void init()**_: opening window for choosing scenario and mode.

#### Example:
```java
public static void main(String[] args) {
	init(); // opening window
	ClientThread client = new ClientThread(); // initiate game
	client.start(); // starts thread
}
```
