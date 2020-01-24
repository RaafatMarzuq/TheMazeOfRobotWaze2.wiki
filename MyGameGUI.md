_This class represent a MyGameGUI object._

**Constructors:**

public MyGameGUI()  - This default constructor initialize the MyGameGUI attributes, and set the game mode, "Manual" or "Automatic".

**Methods:**

1. public void Automatic_Player(int id, int Map) - This method will initialize the Automatic player in our program, after setting the game scenario, we add the Robots & Fruits from the server into our lists and paint them along side the graph(Nodes & Edges).
2. public void setMap(MyGameGUI my_game, int Map) - This method will set the map scenario, its basically the initializing stage for the Manual player mode, the method also add the Robots & Fruits from the server into our lists and paint them along side the graph(Nodes & Edges).
3. public void start_automatic_game(MyGameGUI my_game , game_service game) - This method will start a Thread that runs our automatic player, this method is called from the method "Automatic_Player" this player is updated after each move & fruit eat.
4. private String[] getScore() - This method will return the score of the Robots in the end of the game.
5. public void start_manual_game(game_service game ,MyGameGUI my_game) - This method will start a new Thread which will run our "Manual game player" this player is updated after each move & fruit eat.
6. private  void moveRobots(game_service game, DGraph gg ,MyGameGUI my_game) - This method will move the Robot over the graph, we set the Robot first location near the closest fruit(a method we wrote which basically calculate the distance from the robot to each fruit), and then moves the Robot each time to the closest fruit.
7. private Fruits closest_fruit(int robot_source) - This method will return the closest fruit to a given robot source location.
8. private  void update_robots_and_fruits() - This method will update the lists of our Robots & Fruits after each move or if the robot ate a fruit and the repaint them into the graph with the new location of the objects.
9. public void drawFruits() - This method will draw the Fruit objects on the graph from our list that we retrieved from the server.
10. public void drawRobots() - This method will draw the Robot objects on the graph from our list that we retrieved from the server. 
11. private void updateGraph() - This method will update our graph after each change made.
12. public game_service getGame_serv() - This method will return the getGame_serv attribute.
13. public void setGame_serv(game_service game_serv) - This method will get a game_serv argument and set it to the Game_serv attribute. 
14. public KML_save getK1() - This method will return the KML we are working with.
15. private List<node_data> shortPath(int id, int dest) - This method uses the algorithm we wrote two assignments ago, which basically get a source node and a destination node and return a list filled with nodes which represent the shortest nodes path we need to go in order to go from the source to the destination. 