_This class represent a KML_Saver object._

**Constructors:**

public KML_save(int level, game_service game) - A simple constructor that initialize the KML_save attributes and calls the method KML_Start().

**Methods:**

1. private void KML_Start() - This method initialize the working platform to the KML.
2. private void KML_node() - This method initialize the node icon to the KML.
3. private void KML_Fruit() - This method initialize the Fruits icon to the KML (Type 1 which stands for an apple or Type -1 which stands for a Banana.
4. private void KML_Robot() - This method initialize the Robots icon to the KML.
5. public void Place_Mark(String style, String location) - This method is used in paint, basically after painting each element, this method send the location of each element into the KML.
6. public void KML_Stop() - This method will stop the KML.
