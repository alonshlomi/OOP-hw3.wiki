# ServerDB class  

This static class implements the connection between the game and data-base and  
allows to get info from it.  

Class variables:  
* _String jdbcUrl_: for data-base connection.
* _String jdbcUser_: for data-base connection.
* _String jdbcUserPassword_: for data-base connection.
* _int MAX_MOVES_: for game that is not one of the cases.
* _int[] LEVELS_: maximum moves allowed for each level.
* _Connection connection_: connects to data-base.

### Functions implemented:  
* _**int gamesPlayedCount(int user_id)**_: Returns the games played by _user_id_.
* _**int getCurrentLevel(int user_id)**_: Returns the current level of _user_id_.
* _**String[][] bestScores(int level_id)**_: Returns array of level_id data.
* _**double[] myBestScore(int user_id, int level_id)**_: Returns the user_id best score in given level_id.
* _**int[] myPosition(int user_id, int level_id)**_: Returns user_id position in given level_id in relation to the class.

#### Example:
```java
int games_played = ServerDB.gamesPlayedCount(205487747);
int curr_level = ServerDB.getCurrentLevel(31313131);
```