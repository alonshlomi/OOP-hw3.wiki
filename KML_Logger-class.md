# KML_Logger class

This class helps us to export a KML file from our game.

Object variables:
* _int scenario_: the scenario of the game.
* _StringBuilder content_: the content of the file.

### Constructors and methods implemented: 
* _**private KML_Logger(int scenario)**_: private constructor for Singelton use and initialize the beginning of the file.
* _**public void start()**_: initiate the beginning of the file by scenario number.
* _**public void addPlacemark(Point3D coordinate, String obj_type)**_: add placemark in KML file.
* _**public void end()**_: closing the file.
* _**public void export()**_: writing to a file.
* _**public static KML_Logger getInstance(int scenario)**_: static function that creates a only one object of KML_Logger type. (Singelton Design Pattern)

#### Example:
```java
KML_Logger kml = KML_Logger.getInstance(2); // initiate kml file in scenario 2
kml.start(); // the beginning of the file
kml.addPlacemark(new Point3D(3,5),"fruit"); // add placemark of a fruit with given coordinate
kml.end(); // close the string
kml.export() // export to a file located in "data" folder and called 2.kml
```