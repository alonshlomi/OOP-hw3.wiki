# MyGameGUI class 
This class is a GUI class which draw the game arena.
Extends _JFrame_ class and implements _MouseListener_ interface.

Object variables:
* _GameArena arena_: the arena which going to be drawn.
* _boolean auto_game_: variable indicates whether is auto game or not.

### Constructors and methods implemented:
* _**public MyGameGUI(GameArena arena, boolean b)**_: constructor initiate the GUI.
* _**private void initGUI()**_: initiate the game window.
* _**private void setTime(Graphics2D g)**_: draws the remaining time of the game.
* _**public void paint(Graphics g)**_: Painting arena using buffered image to avoid frame flashing.
* _**private void paintGraph(Graphics2D g)**_: paints graph's nodes and edges.
* _**private void paintFruits(Graphics2D g)**_: paints the game fruits.
* _**private void paintRobots(Graphics2D g)**_: paints the game robots.
* _**private double scale(double data, double r_min, double r_max, double t_min, double t_max)**_: scale a coordinate by given parameters.
* _**private double scaleBack(double scaled_data, double r_min, double r_max, double t_min, double t_max)**_: scale back.
* _**public void mouseClicked(MouseEvent e)**_: avaliable on manual mode, for choosing to robot to be moved.

#### Example:
```java
GameArena arena = new GameArena(2); // initiate scenario 2.
MyGameGUI gui = new MyGameGUI(arena,false); // draw scenario 2 in manual mode.
```